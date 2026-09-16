# Macrocare — review findings, rounds 1–5

_71 raw findings from a 10-dimension adversarial review. **58 fixed**, 2 rejected/reclassified after measurement, 11 remaining (5 medium, 6 low). Zero critical or high outstanding. Every fix re-verified against real Directus data and a running server._

## Remaining

| Sev | File:line | Issue |
|---|---|---|
| medium | `src/Components/Home/Home.jsx:192` | Destinations carousel pager advances by a raw modulo, desynchronising the page counter, the dots, and the visible cards |
| medium | `src/Components/Home/TopTreatments/TopTreatments.jsx:100` | Switching to a country with no priced treatments unmounts the whole section, taking the country selector with it — the visitor cannot switch back |
| medium | `src/Components/Partners/PartnerDetails/Hospital/HospitalContent/HospitalContent.jsx:59` | Departments and Gallery tabs are always rendered even when the hospital has no specialties or photos, producing an empty panel |
| medium | `src/Components/Treatments/TreatmentsSection/TreatmentsSection.jsx:112` | Partner and destination pages show FX-converted prices with no estimate/FX disclaimer that every other price surface carries |
| medium | `src/app/[locale]/careers/page.jsx:10` | careers and advisory hand-build metadata and skip setSeoData, losing per-page OG/Twitter tags |
| low | `src/Components/Navbar/LanguageSwicherBtn/page.jsx:158` | Language and currency switchers have untranslated English accessible names |
| low | `src/Components/common/TextEditor.jsx:204` | Hardcoded English aria-labels override translated title attributes |
| low | `src/app/[locale]/advisory/page.jsx:68` | Advisory BreadcrumbList omits the Home crumb that every other page emits |
| low | `src/app/[locale]/not-found.jsx:9` | 404 and partner-onboarding page titles are English-only across all 9 locales |
| low | `src/app/[locale]/partners/[slug]/page.jsx:49` | generateMetadata builds og:image from partnerDetails.logo without the null guard the render path uses |
| low | `src/app/api/catalogs/route.js:146` | Six read routes swallow fetch exceptions with no logging |

## Rejected / reclassified after measurement

Both were investigated against live data rather than taken at face value.

- **"Homepage destination cards lose their name in 7 locales"** — measured 0 empty headings on `/de`, `/fr`, `/ru`. Not reproducible; rejected.
- **"21 published treatments are unreachable because the page 404s when the category is unreadable"** — the cause is not an unreadable category. All 166 published treatments have a category; for these 21 that category is in **draft**. They are Macrocare *App* services (`chat`, `call`, `home-nursing`, `vitamin-drip`, `flu-vaccine`, `consultation`, …) across six draft categories: `emergency` (6), `home-services` (7), `general` (3), `alternative-medicine` (2), `instant-consultation` (2), `out-patient-services` (1). The 404 is correct behaviour — the categories are draft on purpose, and "fixing" it would publish app-only services on the medical-tourism site. **This is an editorial decision for Hassan, not a code change.** Publish the category if the treatments belong on the website; otherwise leave as is.

## Fixed in round 5

Lead capture: contact-form double-submit, contact-form email carry-over, quotation
treatment dropdown capped at 100 of 166 published treatments (+ whole-dropdown crash on a
missing translation), PersonalInfoStep prefill overwriting live typing, LeadCaptureModal
treating 4xx/5xx as success.

SEO: unbounded duplicate URLs on the treatment-detail route (now a 308 to the canonical
category), sitemap `date_updated` — fixed in **Directus**, not code: the Website API policy
genuinely denied that field on `categories`, `governorates` and `partners`, so 3 of 5
collections shipped a synthetic lastmod. Grant added; the code's retry-without fallback
stays as defence.

Accessibility: blog topic filter was keyboard-dead (`display:none` on the real checkbox —
0 of 10 focusable, now 10 of 10), `<button>` nested inside `<Link>`.

RTL: `/app` CTA no longer forces `dir="ltr"` over translated Arabic content.

Correctness/robustness: partner-directory request sequencing, OTP slot corruption,
unbounded PII retention in localStorage, API input validation (`limit` clamp, id
validation, pre-parse upload size check), global error boundary, gallery off-by-one,
locale-correct dates and number grouping via a single exported `INTL_LOCALE`.

---

## Detail

### MEDIUM — Blog topic filter checkboxes use `className="hidden"`, making the entire filter unreachable by keyboard
**`src/Components/Blog/TopicsFilter/TopicsFilter.jsx:116`**

Both the "all" checkbox (lines 116-121) and every topic checkbox (lines 139-144) are rendered with `className="hidden"`, which is Tailwind's `display: none`. Elements with `display: none` are removed from the tab order and from the accessibility tree, so the `<input>` never receives focus and the wrapping `<label>` (lines 104 / 126) — a `<label>`, not a button — is not focusable either. The visual state is carried entirely by the sibling `<div>` at lines 111 / 134. The only way to change the topic is a pointer click on the label. Note the contrast with the intentionally accessible pattern used elsewhere in the same tree (e.g. `CatalogDetailTap.jsx:30-46` implements full arrow-key tab navigation).

**Failure:** On /[locale]/blog, tab through the page with a keyboard (or navigate with a screen reader). Focus goes from the search Input straight past the entire Topics card to the article links — the topic filter is announced as static text and cannot be operated at all. Pointer users are unaffected, so the defect is invisible in normal manual testing.

**Suggested fix:** Replace `className="hidden"` with a visually-hidden-but-focusable class (`sr-only` / `opacity-0 absolute`), or convert the rows to `<button type="button" aria-pressed={...}>` since they behave as a single-select radio group rather than independent checkboxes.

### MEDIUM — Contact form Send button has no in-flight guard, so a double click creates two leads
**`src/Components/Contact/Contact.jsx:351`**

The Send button's only disabled condition is `medicalComplain === '' || !!emailError` — there is no isSubmitting state anywhere in the component. handleSubmit (line 84) is async and wrapped in toast.promise; the step only changes to 4 inside the .then at line 108, which happens after the round trip. Between the click and the response the button remains enabled with unchanged state, so a second click fires a second complete POST to /api/inbox. Compare ContactFormModal.jsx, which does guard this with isSubmitting (lines 29, 128, 316).

**Failure:** On a slow mobile connection a user taps Send, sees no immediate change beyond the toast, and taps again. Two identical contact_us rows are created and the sales team calls the same person twice.

**Suggested fix:** Add an isSubmitting state set before the fetch and cleared in both branches, and include it in the button's disabled condition — the same pattern already used in ContactFormModal.jsx.

### MEDIUM — Contact form reset does not clear the email field, so a follow-up enquiry carries the previous submitter's address
**`src/Components/Contact/Contact.jsx:122`**

handleReset resets currentStep, phone, phone_full, country_code, phone_number, firstName, lastName, medicalComplain and errors (lines 123-134) but never calls setEmail("") or setEmailError(""). It is wired to ContactComplete's onReset (line 150), which is the only path back to step 1 after a successful submission. The email state therefore survives into the next submission and is re-sent by handleSubmit line 92, which spreads `...(email.trim() ? { email: email.trim() } : {})`.

**Failure:** Two people use the contact form on the same device/session (a clinic reception terminal, or one user sending a second enquiry on behalf of a relative). The second lead is written with the first person's email address, so the Directus acknowledgement flow emails the wrong recipient with the second person's medical complaint.

**Suggested fix:** Add setEmail("") and setEmailError("") to handleReset.

### MEDIUM — Destinations carousel pager advances by a raw modulo, desynchronising the page counter, the dots, and the visible cards
**`src/Components/Home/Home.jsx:192`**

`handleNextDestination` (line 192) sets `(prev + 5) % filteredDestinations.length` and `handlePrevDestination` (line 197) mirrors it. That index is not page-aligned whenever the list length is not a multiple of 5. Everything that reads the index, however, assumes alignment: the counter at line 503 renders `Math.floor(currentDestinationIndex / 5) + 1 / Math.ceil(filteredDestinations.length / 5)`, the active dot at line 618 is `Math.floor(currentDestinationIndex / 5)`, and the dot click handler at line 622 writes back an aligned `i * 5`. The card window itself (lines 516-522) wraps with `(currentDestinationIndex + i) % length`, so misaligned pages re-show cards from the previous page.

**Failure:** With 12 published destinations (the common case — the list is not a multiple of 5), press the next arrow three times on the homepage "Preferred Destinations" slider. Indices go 0 → 5 → 10 → 3. At index 3 the counter reads "1 / 3" and the first dot lights up, while the grid is showing destinations 3,4,5,6,7 — i.e. two cards the visitor already saw on "page 1" and three from "page 2". Continuing to press next never returns to a clean page boundary until the index happens to wrap back to 0.

**Suggested fix:** Track a page index rather than an item index (`setPage(p => (p + 1) % pageCount)`) and derive the slice as `page * 5`, so the arrows, the counter, and the dots all read from the same aligned value.

### MEDIUM — Trust-stat counts hardcode en-US grouping for 6 locales
**`src/Components/Home/MedicalStatics.jsx:13`**

`const nf = new Intl.NumberFormat(locale === 'ar' ? 'ar-EG' : 'en-US');` — the same en-US hardcoding as the price formatter, applied to homepage trust statistics. `nf.format(stat.value)` at line 30 renders patientsServed / providers / doctors / destinations counts from Directus. Two more instances of the identical pattern: src/Components/Home/HeroSection.jsx:26 (`new Intl.NumberFormat(isRTL ? 'ar-EG' : 'en-US')`, used for the hero trust stats) and src/Components/join-as-partner/hero.jsx:12 (used for the partner-page network stats at lines 18-20). Note the codebase gets this right elsewhere — src/Components/Advisory/OpportunityCard.jsx:18 correctly does `toLocaleString(locale === 'ar' ? 'ar-EG' : locale)`, passing the real locale through.

**Failure:** A German visitor on /de sees a patients-served count of 50000 rendered as `50,000+` instead of `50.000+`; French and Russian visitors see `50,000+` instead of `50 000+`. Because German and French use the comma as a decimal separator, `50,000` is read as fifty.

**Suggested fix:** Import and use the existing `INTL_LOCALE` map from src/utils/country/config.js (line 183), or simply pass the locale directly: `new Intl.NumberFormat(locale)` — next-intl locales are already valid BCP-47 tags. Apply the same change at src/Components/Home/HeroSection.jsx:26 and src/Components/join-as-partner/hero.jsx:12.

### MEDIUM — Home lead form writes patient name and phone to localStorage under keys nothing ever removes
**`src/Components/Home/RequestQuotationForm/RequestQuotationForm.jsx:141`**

On successful submission the form persists PII to localStorage: firstName, lastName, phone (full E.164), country_code and phone_number (lines 141-145). PersonalInfoStep reads these back (lines 57-59) but its cleanup at lines 99-101 removes only the legacy keys 'fName', 'lName' and 'Phone' — none of the five keys this form actually writes. Nothing else in the codebase deletes them (verified: the only other localStorage writers are ThemeContext and CountryContext). This directly contradicts the deliberate choice documented for the quotation draft, which uses sessionStorage precisely so that "sessionStorage (not localStorage) keeps PII off the device after tab close" (RequestQuotationMainPage.jsx:105).

**Failure:** A patient submits the homepage enquiry form on a shared or public computer. Their full name and phone number remain in localStorage indefinitely, and are auto-filled into the quotation form for the next person who visits macro.care on that browser.

**Suggested fix:** Switch these writes to sessionStorage, and make PersonalInfoStep's cleanup remove the keys that are actually written ('firstName', 'lastName', 'phone', 'country_code', 'phone_number') rather than the dead 'fName'/'lName'/'Phone' keys.

### MEDIUM — Switching to a country with no priced treatments unmounts the whole section, taking the country selector with it
**`src/Components/Home/TopTreatments/TopTreatments.jsx:100`**

`loadCountry` (lines 44-65) deliberately applies an empty result — `if (Array.isArray(data.items)) setItems(data.items)` at line 56 — so an empty response sets `items` to `[]`. Line 100 then does `if (!items.length) return null;`, which removes the entire `<section>`, including the country `<select>` (line 133) and currency `<select>` (line 153) that the visitor just used, and the "Explore all treatments" CTA (line 249). There is no empty state and no "no priced treatments for <country> yet" message.

**Failure:** On the homepage, open the "Top Treatments" country selector and pick a country with no `partners_catalog` price rows (any of the ~190 non-curated origins now selectable via `listAllCountries`). The `/api/top-treatments` response comes back with `items: []`, the heading, the price cards and both selectors vanish mid-interaction, and the page silently reflows. The visitor cannot undo the choice from this section — the only remaining control is the header RegionPicker, which is a different widget elsewhere on the page.

**Suggested fix:** Keep the section mounted whenever the visitor has interacted (or whenever `initialData` was non-empty) and render a short empty message in place of the grid, so the selectors stay available to change the choice back.

### MEDIUM — Lead modal reports a conversion before the POST and never surfaces a failure, unlike every other lead form
**`src/Components/LeadCapture/LeadCaptureModal.jsx:88`**

`LeadCaptureModal.handleSubmit` calls `trackLead(origin, { captured: 'yes' })` at line 88 — before the request is even issued — then fires `/api/inbox` at line 112 fire-and-forget, `.catch()`-ing to `console.error` at line 117, and unconditionally calls `proceed(true)` at line 121 (which runs `onComplete` and closes the modal). The HTTP status is never inspected.

Every other `/api/inbox` caller does the opposite: it checks `response.ok`, throws on failure, fires `trackLead` only inside the success `.then()`, and shows an error toast:
- src/Components/Contact/Contact.jsx:94-112 (trackLead at :107, `error: <b>{common('error')}</b>`)
- src/Components/Home/RequestQuotationForm/RequestQuotationForm.jsx:127-160 (trackLead at :140)
- src/Components/Partners/PartnerDetails/BookNow/BookNow.jsx:203-240 (trackLead at :233)
- src/Components/join-as-partner/pricing/ContactFormModal.jsx:143-180 (trackLead at :156)
- src/Components/Advisory/AdvisoryInquiryForm.jsx:101-113 (`if (!res.ok) throw`, trackLead at :107, `toast.error` on catch)

The modal's own header comment (LeadCaptureModal.jsx:19) and LeadCTABand.jsx:15 state this path produces ~49% of all platform leads, so the divergence applies to the largest single lead source.

**Failure:** A visitor on a shared/CGNAT IP taps the floating WhatsApp button (origin `whatsapp_floating`) after the office has already submitted 10 leads in the last minute. `/api/inbox` returns 429 (src/app/api/inbox/route.js:46-52). LeadCaptureModal has already pushed `generate_lead` to GA4, ignores the 429, opens WhatsApp and closes. The visitor believes their details were sent, no error toast appears, and GA4 records a conversion for a lead that never reached Directus. The same happens on any 400 from `validateLeadPayload` or a 500 upstream. Identical failures on Contact/BookNow/Advisory produce a visible error toast and no conversion event.

**Suggested fix:** Keep the synchronous `proceed()` (the popup-blocker constraint is real), but attach a handler to the in-flight promise: move `trackLead` into a `.then()` that checks `response.ok`, and on failure fire a distinct event (e.g. `trackEvent('lead_capture_failed', { source: origin })`) so the loss is visible in GA even though the UI has already navigated. At minimum, gate `trackLead` on `response.ok` so GA lead counts from the modal are comparable with the other forms.

### MEDIUM — Partner directory has no request sequencing — a slow response overwrites a newer page/filter
**`src/Components/Partners/MainComponent/MainComponent.jsx:153`**

The single fetch effect (lines 91-99) fires `getPartners()` on every change to selectedType, selectedCity, selectedSpecialty, searchTerm or currentPage. `getPartners` (line 126) awaits axios and unconditionally calls `setPartners(list)` (line 153), `setPartnersCount` (155) and `setTotalPages` (156) with no monotonic request id, no AbortController and no cleanup returned from the effect. Nothing ties a response back to the state that requested it. The rest of this codebase already solves this exact problem — Home.jsx:98/108/119 uses `searchSeq` plus an AbortController, TopTreatments.jsx:42/46/52 and TopProviders.jsx:37/40/46 use a `reqId` ref — so the omission here is an outlier, not a house style. `setISFiltering(false)` at line 141 also fires from whichever response lands first, clearing the spinner while a newer request is still in flight.

**Failure:** Visitor on /en/partners clicks page 2 then, ~200ms later, page 3. Two requests are in flight. Request 2 (offset 12) is slower and resolves after request 3 (offset 24). `setPartners` runs twice and the last write wins, so the grid shows page 2's partners while the Pagination component (line 255, driven by `currentPage`) shows page 3 as active. The same happens when a filter is changed while a previous filter's request is outstanding, leaving the sidebar and the results disagreeing with no error shown.

**Suggested fix:** Add a `const reqId = useRef(0)` and capture `const id = ++reqId.current` at the top of getPartners; guard every setState with `if (id !== reqId.current) return;` — the exact pattern already used in TopProviders.jsx lines 40/46/52. Optionally also return an AbortController cleanup from the effect at line 99.

### MEDIUM — Departments and Gallery tabs are always rendered even when the hospital has no specialties or photos, producing an empty panel
**`src/Components/Partners/PartnerDetails/Hospital/HospitalContent/HospitalContent.jsx:59`**

The Branches tab is correctly gated on data — line 56 renders it only `{partnerDetails.branches && partnerDetails.branches.length > 0 && …}`. The Departments tab (line 59) and the Gallery tab (line 60) have no such guard. Their panels are `partnerDetails.specialties.map(...)` (line 91) and `<Gallery gallery={partnerDetails.gallery} />` (line 119); `Gallery` in turn is an unguarded `gallery.map(...)` with no empty branch (`src/Components/Partners/PartnerDetails/Gallery/Gallery.jsx:15`). The partner query at `src/app/[locale]/partners/[slug]/page.jsx:245` requests `specialties.specialties_id...` and `gallery.*`, so both come back as empty arrays for a hospital that has none.

**Failure:** Open /[locale]/partners/<hospital-slug> for any hospital whose Directus record has no specialties or no gallery images. The "Departments" and "Gallery" pills are offered as normal, but clicking either replaces the overview with just an `<h2>` heading and a 300-400px blank region (the `min-h-[300px] md:min-h-[400px]` container at line 65). There is no "nothing here yet" message and no way to tell the empty state from a failed load.

**Suggested fix:** Gate the Departments and Gallery TapButtons on `partnerDetails.specialties?.length` / `partnerDetails.gallery?.length` the same way Branches is gated on line 56, and give `Gallery.jsx` an early `if (!gallery?.length) return null;`.

### MEDIUM — OTP box editing collapses the code — clearing a middle digit silently shifts the remaining digits left
**`src/Components/RequestJoinPartner/EmailVerificationStep.jsx:434`**

The 4-box OTP input stores the code as a single string `emailOtp` and rebuilds it on every change with `const newOtp = emailOtp.split(''); newOtp[index] = value; const updatedOtp = newOtp.join('');` (lines 434-436). `join('')` drops empty strings and sparse holes, so the array index and the string position stop corresponding as soon as any box is cleared or a box is filled out of order. Box N renders `emailOtp[index]` (line 430), so the display re-derives from the collapsed string and the digits visibly shift. `onKeyDown` (line 457) only intercepts Backspace when the box is already empty, so a Backspace on a filled box falls through to the native input and fires onChange with `value === ''`, taking exactly this path. The auto-verify gate at line 450 (`updatedOtp.length === 4`) then also stops matching what the user sees. The identical code exists in PhoneVerificationStep.jsx lines 210-213 with `phoneOtp`.

**Failure:** Partner types 1,2,3,4 into the four boxes (emailOtp === "1234"). They notice a typo in box 2, click it and press Backspace. onChange fires with value '' → newOtp = ['1','','3','4'] → join('') → "134". The boxes now display 1, 3, 4, (empty): the digits from boxes 3 and 4 have jumped one position left, box 4 looks empty, and the user's original 4th digit is gone. Auto-verify no longer fires (length 3) and retyping produces a different code than the one that was emailed.

**Suggested fix:** Store the OTP as a fixed-length array of 4 characters (or pad with a placeholder before join), e.g. `const chars = Array.from({length: 4}, (_, i) => emailOtp[i] || ' '); chars[index] = value || ' '; setEmailOtp(chars.join('').trimEnd())` — or better, keep `useState(['','','',''])` and only join when submitting. Apply the same fix to PhoneVerificationStep.jsx:210.

### MEDIUM — Treatment dropdown fetches the catalog with no `limit`, so 77 of 177 treatments are unselectable
**`src/Components/RequestQuotation/MedicalDetailsStep.jsx:156`**

The request is `${apiAppUrl}/catalog?fields=id,translations.name,translations.brief&deep[translations][_filter][languages_code]=${lang}` with no `limit` parameter. Directus applies its default page size of 100. The backend currently holds 177 catalog items (verified: /items/catalog?aggregate[count]=id returns 177). The result is mapped straight into the react-select options at lines 160-163, so only the first 100 treatments ever appear, and there is no server-side search to reach the rest.

**Failure:** A patient on step 2 of /request-quotation looks for a treatment that sorts beyond position 100 in Directus' default order. It is absent from the dropdown, so they either abandon or pick a wrong/adjacent procedure, and the lead reaches sales with the wrong catalog attached.

**Suggested fix:** Add `&limit=-1` (as the treatment×destination pages already do) or paginate/serve the options through an internal API route with search.

### MEDIUM — Effect keyed on FormInputsData overwrites the name/phone the user is typing when the provider deep-link resolves
**`src/Components/RequestQuotation/PersonalInfoStep.jsx:55`**

The effect at lines 55-71 unconditionally overwrites formData.firstName/lastName/phoneNumber from localStorage (falling back to FormInputsData), and its dependency array is `[FormInputsData]` — a prop that is a fresh object identity on every parent setFormData. RequestQuotationMainPage runs an async effect (lines 65-101) that fetches the provider's governorate and calls setFormData at line 86 while the user is still on step 1. That new object identity re-runs this effect and replaces whatever has been typed with the stored/previous values.

**Failure:** A user opens /request-quotation?provider=<id> and starts typing their first name immediately. A few hundred milliseconds later the partners lookup resolves, setFormData fires, this effect re-runs, and the half-typed name is replaced by the localStorage value (or blanked). The user sees their input vanish mid-keystroke.

**Suggested fix:** Run the localStorage prefill once with an empty dependency array (or a hasHydrated ref), and merge rather than overwrite fields the user has already edited.

### MEDIUM — Effect keyed on the parent's `formData` object identity overwrites the name and phone the visitor is typing
**`src/Components/RequestQuotation/PersonalInfoStep.jsx:71`**

The effect at lines 55-71 unconditionally writes `firstName`, `lastName` and `phoneNumber` into local state from localStorage, with `FormInputsData.firstName` (etc.) as the fallback and `''` as the final default. Its dependency array is `[FormInputsData]` — the parent's `formData` object, which is replaced (new identity) on every `setFormData` in `RequestQuotationMainPage`. In particular `RequestQuotationMainPage.jsx:86-89` calls `setFormData((prev) => ({ ...prev, selectedDestination: inferredDestination }))` from an async axios response while step 1 is still mounted. At step 1 the parent `formData` only holds `treatment` / `selectedDestination` / `selectedProvider` (lines 58-62), so `FormInputsData.firstName` is `undefined` and the fallback chain resolves to `''`.

**Failure:** Open /[locale]/request-quotation?provider=<partner-id> (the exact URL emitted by Doctor.jsx:114 and RequestQuotationBtn). The parent fires the provider→governorate lookup on mount. The visitor starts typing their first name. When the axios response lands (typically a few hundred ms, longer on mobile networks), `setFormData` creates a new `formData` object, PersonalInfoStep's effect re-runs, and `setFormData(prev => ({...prev, firstName: '', lastName: '', phoneNumber: ''}))` blanks the fields the visitor was filling in.

**Suggested fix:** Run the localStorage prefill once with an empty dependency array (or guard it behind a `didPrefill` ref), rather than re-running it on every parent `formData` identity change.

### MEDIUM — `<button>` nested inside `<Link>` — invalid interactive nesting that produces a duplicate, inert tab stop
**`src/Components/Treatments/RequestQuotationBtn/RequestQuotationBtn.jsx:41`**

Lines 40-45 render `<Link href={href} className="block w-full"><button className="...">…</button></Link>`, i.e. `<a><button></button></a>`. The HTML spec forbids interactive content inside `<a>`; the `<button>` has no `onClick` and no `type`, so it is an independent focusable element that does nothing on its own. The same shape occurs wherever the shared `Button` (which always renders a `<button>`, `src/Components/UI/Button.jsx:42`) is nested in a `Link`: `src/Components/Destinations/GetQuotation/GetQuotation.jsx:41-46`, `src/Components/Navbar/Navbar.jsx:383-387` and `:491-495`, and `src/Components/join-as-partner/pricing/pricing-card.jsx:55-59`.

**Failure:** On a hospital detail page (/[locale]/partners/[slug], sidebar rendered by Hospital.jsx:33), a keyboard user tabs once to reach the anchor and again to reach the nested button, so the single visible "Request a Quotation" CTA consumes two tab stops. Screen readers announce it twice, once as a link and once as a button with no action. Browsers also aggressively normalise this markup — Chrome's parser hoists the `<button>` out of the `<a>` in some hydration paths, which is a known source of React hydration mismatches on this exact pattern.

**Suggested fix:** Drop the inner element and style the `Link` itself (`<Link className="w-full flex items-center justify-center …">`), or give `Button` an `as`/`asChild` prop so it can render an `<a>` when it is the link.

### MEDIUM — Partner and destination pages show FX-converted prices with no estimate/FX disclaimer that every other price surface carries
**`src/Components/Treatments/TreatmentsSection/TreatmentsSection.jsx:112`**

`TreatmentsSection` renders `labels.startFrom` + the formatted price at lines 112-118 and emits no note of any kind anywhere in the component (the file ends at :132 with the grid). It is the price surface on the partner detail page (src/app/[locale]/partners/[slug]/page.jsx:176-190) and the destination detail page (src/app/[locale]/destinations/[destinationId]/page.jsx:175-189).

Every other surface that renders the same `formatFromBase()` output pairs it with a disclaimer:
- src/Components/Home/TopTreatments/TopTreatments.jsx:246-248 — `{t('priceNote', { date: FX_AS_OF })}` ("Treatment prices only … Rates as of {date}.")
- src/app/[locale]/treatments/[treatmentSlug]/diseases/[catalogSlug]/page.jsx:198 — `{Common("treatment_price_only")}`
- src/app/[locale]/destinations/[destinationId]/[catalogSlug]/page.jsx:212 — `{common("priceEstimateNote")}`

The figure is not a quoted price: src/utils/country/config.js:1-8 and :12-17 describe `FX_FROM_BASE` as "INDICATIVE and hand-maintained", stamped `FX_AS_OF = '2026-07-20'` (config.js:14), and `usdToBase()` (config.js:247) routes a USD `partners_catalog.price` through the EGP model base before converting to the display currency. The same pages also diverge on currency control: the treatment×destination page renders a `CurrencySwitcher` next to its price (destinations/[destinationId]/[catalogSlug]/page.jsx:211), the partner and destination detail pages render none.

**Failure:** A Saudi visitor on /ar/partners/<hospital> sees a card reading "ابتداءً من 12,400 ر.س". That number is `partners_catalog.price` (USD) → EGP at a hand-edited rate → SAR at a second hand-edited rate, both dated 2026-07-20, with no on-page indication that it is an estimate, that the rate is indicative, or how old the rate is. On the treatment detail page one click away, the identical treatment shows the same class of figure explicitly labelled "treatment price only". This is the pattern CLAUDE.md's no-fabricated-data rule targets: an unlabelled converted estimate presented as a price.

**Suggested fix:** Add an optional `note` prop to TreatmentsSection rendered under the grid (mirroring TopTreatments.jsx:246-248), and pass `tt('priceNote', { date: FX_AS_OF })` from both call sites — partners/[slug]/page.jsx:176 and destinations/[destinationId]/page.jsx:175. The `TopTreatments.priceNote` key already exists in all 9 locale files.

### MEDIUM — Whole translated section on /app hardcodes dir="ltr", forcing Arabic content LTR
**`src/Components/app/PageContent/PageContent.jsx:173`**

`<section className="py-20 lg:py-28 bg-white relative" dir="ltr">` hardcodes LTR direction on an entire content section. Every string inside it comes from the `ourApp` namespace via `useTranslations('ourApp')` (line 19) and is fully translated into Arabic — I confirmed the values in locales/ar.json: `consult_anytime` = "استشر طبيبك في أي وقت", `instant_call` = "أفضل جودة وخدمة رعاية طبية مكالمة فورية", `instant_connection` = "اتصال فوري", `instant_chat` = "دردشة فورية". This is different from the legitimate `dir="ltr"` uses elsewhere in the codebase, which are all scoped to inherently-LTR content: phone number inputs (src/Components/CountryCodeTel/CountryCodeInput.jsx:154,161) and `tel:` links (src/Components/Contact/Contact.jsx:407, src/Components/Advisory/AdvisoryExperts.jsx:75). Here it wraps translated prose and two CTA buttons. The route is src/app/[locale]/app/page.jsx, which renders for all 9 locales.

**Failure:** Visit /ar/app and scroll to the "استشر طبيبك في أي وقت" CTA section. The heading, body text, and both buttons render left-aligned inside an LTR container while the rest of the page is RTL, and bidi reordering at punctuation boundaries is wrong (trailing punctuation jumps to the wrong end of the line). The sibling section at line 195 also uses `lg:right-0`, which then stays physically right instead of mirroring.

**Suggested fix:** Remove the `dir="ltr"` attribute from the `<section>` at line 173 and let it inherit direction from the `<html dir>` set in src/app/layout.js:96. If a specific child genuinely needs LTR, scope `dir="ltr"` to that child only.

### MEDIUM — Blog dates are formatted with a hardcoded locale key: English on 7 locales, Hijri calendar on Arabic
**`src/app/[locale]/blog/[slug]/page.jsx:118`**

Both visible dates are formatted with `new Date(...).toLocaleDateString(t("en_gb"), {...})` (line 118 for datePublished, line 127 for dateModified). `Common.en_gb` is "en-GB" in every locale file except ar.json, where it is "ar-SA". Two consequences, both verified on production HTML: (1) de/fr/es/it/pl/ru/tr blog posts render English month names — /de/blog/the-complete-guide-to-your-medical-experience-in-egypt shows "2 July 2024" and "14 Aug 2025"; (2) "ar-SA" makes Intl resolve to the islamic-umalqura calendar on the production ICU build, so the Arabic page renders "٢٦ ذو الحجة ١٤٤٥ هـ" for an article whose `<time dateTime>` attribute (and Article schema `datePublished`) says 2024-07-02. The machine-readable and human-readable dates on the same element disagree by calendar system.

**Failure:** GET https://macro.care/ar/blog/the-complete-guide-to-your-medical-experience-in-egypt renders `<time dateTime="2024-07-02T12:00:00.000Z" itemProp="datePublished">٢٦ ذو الحجة ١٤٤٥ هـ</time>`. An Arabic reader sees a Hijri date with no Gregorian equivalent; the same page in German shows "2 July 2024" in English.

**Suggested fix:** Format from the actual route locale rather than a translation key, and pin the calendar: use the `locale` already in scope (line 58) with an explicit BCP-47 tag — e.g. `new Intl.DateTimeFormat(locale === 'ar' ? 'ar-EG' : locale, { calendar: 'gregory', year:'numeric', month:'long', day:'numeric' }).format(d)`. `ar-EG` renders Gregorian Arabic ("٢ يوليو ٢٠٢٤"), matching the ISO attribute.

### MEDIUM — careers and advisory hand-build metadata and skip setSeoData, losing per-page OG/Twitter tags
**`src/app/[locale]/careers/page.jsx:10`**

20 of the 22 routes build metadata through `setSeoData()` (utils/Seo.js:444-530), which always returns `metadataBase`, `robots`, a full `openGraph` block (title, description, per-page `url`, a 1200×630 `images` entry, `locale`, `siteName`), a `twitter` block, `alternates`, and `verification`.

Two pages bypass it:
- src/app/[locale]/careers/page.jsx:10-15 returns only `title`, `description` and `alternates: buildAlternates(locale, 'careers')`. No `openGraph` key at all.
- src/app/[locale]/advisory/page.jsx:28-40 returns `title`, `description`, `alternates`, and an `openGraph` with title/description/url/siteName/locale but **no `images`**, and no `twitter` key.

Next.js merges metadata shallowly per top-level key, so an absent key falls through to the parent layout's value rather than being merged field-by-field. The layout's `openGraph` (src/app/[locale]/layout.jsx:82-96) hardcodes `title: siteTitle`, `description` = the site description, and `url: ${baseUrl}/${locale}` — the locale home page; its `twitter` (layout.jsx:97-104) uses the home title.

**Failure:** Sharing https://macro.care/en/careers on LinkedIn/Facebook resolves the layout's openGraph verbatim: og:title "Macrocare", og:description = the generic site description, and og:url = https://macro.care/en — the homepage, not the careers page. Sharing https://macro.care/en/advisory shows the correct og:title ("Healthcare Investment & M&A Advisory") but no og:image, so the card renders imageless; its twitter:title still comes from the layout and reads the homepage title, contradicting its own og:title. Every setSeoData page gets a correct per-page og:url, og:image and matching twitter card.

**Suggested fix:** Have both pages compose on top of `setSeoData(...)` — e.g. `const base = setSeoData({}, defaltSeoImage, locale, 'careers', t('metaTitle'))` then override `title`/`description` — or, if the translation-driven titles must stay, at minimum add `openGraph.images` and a matching `twitter` block to advisory/page.jsx:32-39 and a complete `openGraph` (with the page's own `url`) to careers/page.jsx:10-15.

### MEDIUM — treatmentSlug route segment is never validated, so an unbounded set of URLs returns HTTP 200 with identical content
**`src/app/[locale]/treatments/[treatmentSlug]/diseases/[catalogSlug]/page.jsx:72`**

The page destructures `resolvedParams.locale` and `resolvedParams.catalogSlug` (lines 71-72) and looks the catalog up by `catalogSlug` alone (`getCatalog`, line 249). `resolvedParams.treatmentSlug` is never read anywhere in the file — not in the fetch, not in the guard at line 76, not in `generateMetadata` (lines 36-37). Every downstream URL is rebuilt from `catalogDetails.category.slug` (lines 44, 86, 89, 96, 139, 171), so breadcrumbs and canonical are correct, but the route itself accepts any string in the first segment. Verified live: /en/treatments/dental-care/diseases/orthodontics-braces, /en/treatments/cardiology/diseases/orthodontics-braces and /en/treatments/total-garbage-slug/diseases/orthodontics-braces all return 200 with full content (the last one canonicalises to the dental-care URL). This creates an infinite crawlable URL space on the site's highest-value programmatic pages and lets any external site mint mislabelled links (a knee procedure served under /treatments/dental-care/…).

**Failure:** Request GET https://macro.care/en/treatments/total-garbage-slug/diseases/orthodontics-braces -> HTTP 200, full treatment page, breadcrumb showing "Dental Care". Confirmed against production. A crawler that discovers a handful of such links can generate unlimited distinct 200 URLs, each one also creating a new `unstable_cache`-backed render.

**Suggested fix:** After the existing guard at line 76, compare the segment to the real category and 404 on mismatch: `if (resolvedParams.treatmentSlug !== catalogDetails.category.slug) notFound();` — and add the same check in `generateMetadata` so the metadata pass agrees with the render pass.

### MEDIUM — 21 published treatments are unreachable because the page 404s when the category is unreadable rather than absent
**`src/app/[locale]/treatments/[treatmentSlug]/diseases/[catalogSlug]/page.jsx:76`**

The guard `if (!catalogDetails || catalogDetails.error || !catalogDetails.category || !catalogDetails.translations || !catalogDetails.translations[0]) notFound();` treats a null `category` as "this treatment does not exist". But `category` comes back null for a *different* reason: the site token's row policy only reads published rows, so a published `catalog` item whose parent `categories` row is still `draft` gets `category: null` from Directus rather than an empty result set. Verified against the backend with the admin token: 21 of the 165 published catalog items (13%) have a non-published category (`second-opinion`/general, `home-nursing`/home-services, `consultation`/out-patient-services, `heart-attack`/emergency, `chat` and `call`/instant-consultation, `vitamin-drip`, `physiotherapy`, `flu-vaccine`, …). `consultation` alone has 80 junction rows to published partners with real prices. Confirmed live: /en/treatments/general/diseases/second-opinion, /en/treatments/home-services/diseases/home-nursing and /en/treatments/emergency/diseases/heart-attack all return 404.

**Failure:** An editor publishes the `consultation` catalog item and prices it at 80 partners, but leaves the `out-patient-services` category as draft. `getCatalog` returns the row with `category: null`; line 76 fires `notFound()`; /en/treatments/out-patient-services/diseases/consultation returns 404 in production. The item is also silently dropped from the sitemap and from `entityTreatments.aggregate` (which requires `cat.category.slug`), so nothing surfaces the problem — the treatment simply never reaches a visitor.

**Suggested fix:** Either surface the condition (log/monitor a published catalog row with an unreadable category so the CMS data gets fixed), or degrade instead of 404ing: render the page without the category chip/breadcrumb crumb when `category` is null and build the canonical from a category-less path. A 404 for a published, priced treatment is the wrong outcome for a CMS state that is trivially reachable.

### MEDIUM — Unvalidated `limit` passthrough on an unthrottled, uncached catalog route
**`src/app/api/catalogs/route.js:122`**

src/app/api/catalogs/route.js:8 reads `limit` from the query string and line 122-124 sets it on the Directus URL verbatim, with no numeric parsing or ceiling. Directus interprets `limit=-1` as unbounded. The route sets `cache: "no-store"` (line 129) and has no `rateLimit()` guard, so every call is a fresh full-table read. The same `limit` is applied to the `slug` branch (lines 34-70), whose field set expands catalog -> partners -> specialties -> address -> governorate translations — the most expensive query in the route set. CONFIRMED LIVE: `GET https://macro.care/api/catalogs?locale=en` -> 70,481 bytes / 0.89 s (Directus default limit); `GET https://macro.care/api/catalogs?locale=en&limit=-1` -> 118,868 bytes / 1.13 s. No frontend caller passes `limit`, `slug`, or `search`: the only consumer is src/Components/RequestJoinPartner/proceduresPrefrences.jsx:121, which sends `locale` and `categoryId` only.

**Failure:** An attacker loops `GET /api/catalogs?limit=-1&search=a` (the `search` branch at lines 115-120 forces an `_icontains` scan across every catalog_translations row). Each request bypasses all caching and returns the full catalog uncompressed at the origin. Sustained, this pins the Node process and the Directus/Postgres backend with no throttle to stop it.

**Suggested fix:** Parse and clamp: `const limit = Math.min(Math.max(parseInt(searchParams.get('limit') ?? '', 10) || 0, 0), 100)` and only set the parameter when it is > 0. Add a `rateLimit()` guard consistent with search/route.js:29, and consider dropping the unused `slug`/`search`/`limit` branches entirely since no caller exercises them.

### MEDIUM — Unvalidated id params forwarded to Directus produce HTTP 500 on client error
**`src/app/api/districts/route.js:36`**

Three routes forward caller-supplied identifiers into a Directus UUID filter with no format check: src/app/api/districts/route.js:36 (`filter[governorate][_eq]`, value from line 7), src/app/api/governorates/route.js:95 (`filter[country][_eq]`, value from line 7), and src/app/api/catalogs/route.js:92 (`filter[category][_eq]`, value from line 9). districts/route.js:19-24 checks only that `governorateId` is present, never that it is a UUID. Directus rejects a non-UUID value with a 5xx, and each route mirrors the upstream status back via `{ status: response.status }` (districts:52, governorates:116, catalogs:139). CONFIRMED LIVE: `GET https://macro.care/api/districts?locale=en&governorateId=abc` -> HTTP 500 `{"error":"Failed to fetch districts from Directus."}`; `GET .../api/governorates?locale=en&countryId=abc` -> HTTP 500; `GET .../api/catalogs?locale=en&categoryId=abc` -> HTTP 500. A malformed client parameter is being reported as a server fault, and every attempt costs a full Directus round trip on an unthrottled route.

**Failure:** A crawler or a stale bookmark hits /api/districts?governorateId=abc. The user gets a 500, the browser console shows a server error, and monitoring/alerting counts it as an application outage. Because none of these three routes is rate limited, a loop over garbage ids generates unlimited Directus 500s and floods the error logs, drowning out real incidents (the same class of noise that made the SSR 500 regression hard to diagnose).

**Suggested fix:** Validate each id against `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i` (and each comma-separated element for the `_in` variants in catalogs/route.js:87-98) and return 400 with a generic message before building the Directus URL.

### MEDIUM — Upload size cap is enforced only after the whole body is buffered in memory
**`src/app/api/files/route.js:34`**

src/app/api/files/route.js:34 calls `await request.formData()`, which fully materialises every part into in-memory Blob/File objects, BEFORE the size check at line 39 (`if (typeof file.size === "number" && file.size > MAX_FILE_BYTES)`) and the MIME check at line 42. Next.js App Router Route Handlers have no default request body limit (the `bodySizeLimit` knob applies to Server Actions only, and next.config.mjs sets nothing — I grepped it), so the 15 MB constant at line 6 never prevents the allocation, it only rejects after the fact. The `await request.formData()` call is also outside the try/catch, which opens at line 53, so a truncated or malformed multipart body rejects unhandled and produces a framework 500 rather than the intended 400. Secondary concern in the same handler: the checks inspect only `formData.get("file")` (line 35), while line 59 forwards the ENTIRE FormData to Directus, so any additional parts a client attaches ride along unchecked, and the client-supplied `folder` field (sent by src/Components/RequestQuotation/RequestQuotationMainPage.jsx:316) is passed through unvalidated even though the Website API policy places no folder restriction on `directus_files` create.

**Failure:** An attacker POSTs a multipart body containing a 1 GB part to /api/files. The Node process allocates the full gigabyte inside `request.formData()` and only then returns 413. Twelve such requests per minute are permitted per bucket, and the X-Forwarded-For flaw makes the per-IP cap meaningless, so the single long-lived EasyPanel Node process is OOM-killed and the entire site goes down.

**Suggested fix:** Reject oversized uploads before parsing: read `request.headers.get('content-length')` and return 413 if it exceeds MAX_FILE_BYTES plus a small multipart overhead, and reject requests with no content-length. Move the `request.formData()` call inside the try/catch so a malformed body yields 400. Validate that the form contains only the expected `file` and `folder` keys, and pin `folder` to the server-side constant rather than trusting the client value.

### MEDIUM — Currency allowlist is narrower than the currency pickers offer — choosing USD or GBP is silently discarded and prices revert
**`src/utils/country/serverCurrency.js:12`**

`resolveVisitorCurrency` gates the visitor's explicit choice on `SUPPORTED_CURRENCIES.includes(chosen)` (line 12). `SUPPORTED_CURRENCIES` (config.js:94) is derived from the 11 featured `COUNTRIES` entries: EGP, SAR, AED, KWD, QAR, OMR, BHD, JOD, IQD, TRY, EUR. It contains neither USD nor GBP.

But the pickers that WRITE the `mc_currency` cookie offer both:
- src/Components/Navbar/RegionPicker/RegionPicker.jsx:11 — `CURRENCY_CHOICES = ['USD','EUR','GBP','SAR','AED','EGP','TRY', ...SUPPORTED_CURRENCIES]`, written to the cookie unconditionally at line 59.
- src/Components/Home/TopTreatments/TopTreatments.jsx:105 — `[...new Set([currency,'USD','EUR','GBP', ...featuredCurrencies, ...SUPPORTED_CURRENCIES])]`, written at line 97.

So the UI writes values the readers refuse. The same gate is duplicated inline at src/app/[locale]/treatments/[treatmentSlug]/diseases/[catalogSlug]/page.jsx:120 and src/app/[locale]/destinations/[destinationId]/[catalogSlug]/page.jsx:139, so all four server read-paths drop the choice. Client-side, TopTreatments.jsx:78 applies the same test on mount — it also refuses to restore USD/GBP, AND leaves `currencyOverride.current` false (line 79 is skipped), so the next country change at line 88 overwrites the choice as well.

USD is not an obscure case: getCountry (config.js:202) returns 'USD' as the fallback for every origin whose currency has no FX rate, so it is the natural pick for a large share of visitors.

**Failure:** Visitor detected as Saudi (`macrocare_country=sa`). In the header RegionPicker they select USD; the cookie `mc_currency=USD` is written and `router.refresh()` runs. On a partner page (src/app/[locale]/partners/[slug]/page.jsx:147) `resolveVisitorCurrency` rejects 'USD' and returns `getCountry('sa').currency` = 'SAR'. Prices render in SAR while the header chip (RegionPicker.jsx:116, which reads the raw cookie at line 37) still reads "USD" — two contradictory currencies on the same screen. Reloading the homepage also snaps the Top Treatments prices back to SAR (TopTreatments.jsx:78).

**Suggested fix:** Validate against the set that can actually be rendered rather than the featured-country set — `FX_FROM_BASE` is the real capability boundary, and `convertFromBase`/`formatFromBase` already return null for anything outside it:

```js
// serverCurrency.js
import { FX_FROM_BASE, getCountry } from '@/utils/country/config';
if (chosen && FX_FROM_BASE[chosen]) return chosen;
```

Apply the same change to the three other copies of the gate (TopTreatments.jsx:78, and the inline versions at the catalog-detail and treatment×destination pages), or better, have all four import one shared `isRenderableCurrency()` helper so they cannot drift again.

### MEDIUM — `hasToken ? ',date_updated' : ''` is wrong — the site token grants no extra field access, so 3 of 5 sitemap collections 403 on every build and ship a synthetic lastmod
**`src/utils/sitemap.js:250`**

Line 250's comment says 'date_updated requires auth on most collections'. I diffed the two policies: the Website API policy (86a39e69…) is a strict superset of the public policy by exactly five collections — opportunity_catalog, opportunity_catalog_translations, partners_opportunities, partners_opportunities_files, partners_opportunities_translations — and is byte-identical on every other collection's field list and row rule. Neither grants `date_updated` on `categories`, `partners` or `governorates`. Verified live against the real policy field sets: `categories?fields=slug,date_updated` → 403, `partners?fields=slug,date_updated` → 403, `governorates?fields=slug,date_updated` → 403; `blogs?fields=slug,date_updated,date_published` → 200 (239 rows) and `catalog` → 200 (165 rows). So on every sitemap regeneration lines 253, 254 and 255 each make a failing request, hit the fallback at line 174, and re-request without the field — three wasted round trips plus a warn log per build — and all treatment-category, partner and destination URLs go out with `DEFAULT_LASTMOD()` (= now) rather than a real modification date.

**Failure:** Any production sitemap build: three 403s, three retries, and ~3,100 partner/category/destination URLs each carrying `lastmod = <build time>`. Search engines see the entire site claim it was modified on every rebuild, which devalues lastmod as a crawl signal. The fallback keeps the URLs, so it is invisible in output — only the console warning on line 178 reveals it.

**Suggested fix:** Grant read on `date_updated` for categories, partners and governorates in policy 86a39e69-f7aa-4dd8-9302-ba36ed1c407f (it is already granted on blogs and implicit via `*` on catalog). Until then, drop the `hasToken` conditional on line 250 — it is based on a false premise and only buys a guaranteed failed request per collection.

### LOW — "+N more photos" overlay overstates the hidden photo count by one
**`src/Components/Destinations/GallerySwiper/GallerySwiper.jsx:48`**

`renderLastImageCard` computes `const remainingPhotos = count - index;` (line 48) and renders `+{remainingPhotos}` (line 53). But the tile carrying the overlay is itself one of the displayed photos, so the number of photos NOT shown is `count - (index + 1)`. The overlay is used at index 2 for the 4-photo layout (line 80) and at index 4 for the 6-or-more layout (line 94), and both are off by one.

**Failure:** On /[locale]/destinations/[destinationId] for a destination with exactly 4 gallery images, three tiles are rendered (indices 0, 1, 2) and the third shows "+2 more photos" — but only one image (index 3) is hidden. With 8 images, five tiles render and the badge claims "+4" when 3 are hidden. Opening the lightbox immediately contradicts the badge.

**Suggested fix:** Change line 48 to `const remainingPhotos = count - index - 1;` and skip the overlay entirely when the result is 0 (i.e. render `renderImageCard` instead), which is what the `count === 3` / `count === 5` special cases on lines 80 and 94 already do.

### LOW — Language and currency switchers have untranslated English accessible names
**`src/Components/Navbar/LanguageSwicherBtn/page.jsx:158`**

`aria-label="Change language"` is hardcoded on the language-switcher trigger. The file imports `useLocale` from next-intl (line 6) but never `useTranslations`, and no `change_language` key exists in any of the 9 locale files (verified against Common). The same pattern appears in src/Components/CurrencySwitcher/CurrencySwitcher.jsx, which has no translator at all: line 23 `<span className="sr-only">Currency</span>` and line 28 `aria-label="Display currency"`, with no `display_currency` key in any locale. These are the two controls an Arabic- or German-only visitor is most likely to need, and they are the least likely to be reachable by guessing from an icon.

**Failure:** An Arabic-speaking screen-reader user on /ar tabs to the navbar. The control that would let them change language is announced as "Change language" in English; the currency selector is announced as "Display currency". Neither name is in a language they read.

**Suggested fix:** Add `Common.change_language` and `Common.display_currency` keys to all 9 locale files, then wire them up: `const t = useTranslations('Common')` in LanguageSwicherBtn/page.jsx and CurrencySwitcher.jsx, and replace the literals at LanguageSwicherBtn/page.jsx:158 and CurrencySwitcher.jsx:23,28.

### LOW — Coordinate access is missing the optional-chaining guard that its hospital counterpart received
**`src/Components/Partners/PartnerDetails/Doctors/Doctor.jsx:20`**

Lines 20-21 read `parseFloat(partnerDetails?.address?.location?.coordinates[1])` and `...coordinates[0]`. The optional chain terminates at `location`, so `coordinates` is indexed unconditionally. The equivalent lines in the sibling component, `src/Components/Partners/PartnerDetails/Hospital/HospitalContent/HospitalContent.jsx:17-18`, use `coordinates?.[1]` / `coordinates?.[0]` — that guard was added deliberately in commit 9c2f5f8 ("Hospital detail (name/description + coordinates[] guard)"), but the identical pattern in Doctor.jsx was left unguarded.

**Failure:** If a partner's `address.location` is a non-null object without a `coordinates` array (a partially-written geometry row, or a Directus field-permission change that returns the geometry wrapper without its payload), the optional chain does not short-circuit and line 20 throws `TypeError: Cannot read properties of undefined (reading '1')` during server rendering, 500-ing every doctor detail page. Hospital detail pages under the same data condition degrade gracefully to `NaN` and simply hide the map (guarded at line 148).

**Suggested fix:** Match the hospital component: `partnerDetails?.address?.location?.coordinates?.[1]` and `?.[0]` on lines 20-21.

### LOW — UI/Select is never imported anywhere and contains a React-invalid `selected` attribute
**`src/Components/UI/Select.jsx:33`**

I resolved every `import`/dynamic-import specifier across `src/`, `utils/` and `scripts/` against the file tree: `src/Components/UI/Select.jsx` is the only component in `src/Components/**` with zero importers (the other apparent orphan, `src/Components/Splide/index.js`, is imported as the directory barrel `@/Components/Splide` by `Treatments/DetailsSlider.jsx:6` and `AvailableAtSlider.jsx:4`). Every select in the app is hand-rolled instead — `RegionPicker.jsx:76`, `TopTreatments.jsx:133`, `AdvisoryInquiryForm.jsx:180`, `Partners/CitySelect`, `Partners/SpecialtySelect`, `RequestQuotation/CountrySelect`. The file also carries a defect that would surface the moment anyone did adopt it: line 33 is `<option value="" disabled selected hidden>`, and React does not support `selected` on `<option>` (it warns and ignores it, requiring `value`/`defaultValue` on the `<select>` instead).

**Failure:** A developer reaching for the design-system select imports `@/Components/UI/Select`, passes no `value`, and the placeholder option is not preselected — the first real option shows instead — while React logs `Use the defaultValue or value props on <select> instead of setting selected on <option>`. Meanwhile the file reads as a supported primitive alongside `UI/Input` and `UI/Button`, both of which are genuinely used.

**Suggested fix:** Delete the file, or fix line 33 (drive the placeholder from the `<select>`'s `value`) and actually adopt it in the hand-rolled selects listed above.

### LOW — Hardcoded English aria-labels override translated title attributes
**`src/Components/common/TextEditor.jsx:204`**

The toolbar buttons pass a translated string to `title` but a hardcoded English string to `aria-label`: line 204 `aria-label="Insert link" title={t("insert_link")}`, line 207 `aria-label="Remove link" title={t("remove_link")}`, line 211 `aria-label="Clear formatting" title={t("clear_formatting")}`. The translations exist and are used (Common.insert_link, Common.remove_link, Common.clear_formatting are present in all 9 locales), and `t` is bound to Common at line 110. Because aria-label takes precedence over title in the accessible-name computation, the hardcoded English wins for assistive technology — the translated title is only ever seen as a mouse tooltip. Line 201 also has an untranslated `role="toolbar" aria-label="Formatting options"` with no corresponding key in any locale.

**Failure:** An Arabic or German screen-reader user opens the partner-onboarding rich-text editor (src/Components/RequestJoinPartner/OrganizationInfoStep.jsx:400,407). The toolbar is announced as "Formatting options", "Insert link", "Remove link", "Clear formatting" in English, while every other control on the page is announced in their language.

**Suggested fix:** Change lines 204/207/211 to `aria-label={t("insert_link")}` / `t("remove_link")` / `t("clear_formatting")` respectively (drop the now-redundant separate title, or keep it identical). Add a `Common.formatting_options` key to all 9 locale files for line 201.

### LOW — Advisory BreadcrumbList omits the Home crumb that every other page emits
**`src/app/[locale]/advisory/page.jsx:68`**

src/app/[locale]/advisory/page.jsx:68-70 calls `buildBreadcrumbData([{ name: t('heroTitle'), url: '/advisory' }], locale)` — a single item.

Every other page that emits a BreadcrumbList starts with a Home crumb:
- src/app/[locale]/about/page.jsx:32-38 — `{ name: common('Home'), url: '' }, { name: t('About Macrocare'), url: '/about' }`
- src/app/[locale]/blog/page.jsx:71-74
- src/app/[locale]/destinations/page.jsx:98-101
- src/app/[locale]/faq/page.jsx:38-41
- src/app/[locale]/partners/page.jsx:73-76
- src/app/[locale]/treatments/page.jsx:58-64

With one item, `buildBreadcrumbData` (utils/Seo.js:188-209) also returns `ui: null` because of the `normalizedItems.length < 2` guard at :191, so the page silently renders no visible breadcrumb while still emitting a one-item `BreadcrumbList` node into its schema graph at advisory/page.jsx:86.

**Failure:** Google parses the /advisory JSON-LD and finds a BreadcrumbList whose only ListItem at position 1 is the page itself. No parent path is declared, so the advisory page cannot inherit breadcrumb display in SERPs the way /about, /faq, /blog and /treatments do, and the site's breadcrumb graph has a disconnected node. The visible breadcrumb bar present on /about-class pages is also absent here, because the `< 2` guard nulled the UI payload.

**Suggested fix:** Change advisory/page.jsx:68-70 to `buildBreadcrumbData([{ name: common('Home'), url: '' }, { name: t('heroTitle'), url: '/advisory' }], locale)` (adding a `Common` translator alongside the existing `Advisory` one), and render `<Breadcrumb link={...} parentPage={...} currentPage={...} />` from the now-populated `breadcrumbData.ui`, matching the detail pages.

### LOW — 404 and partner-onboarding page titles are English-only across all 9 locales
**`src/app/[locale]/not-found.jsx:9`**

`export const metadata = { title: 'Page not found', ... }` is a static object, so it cannot vary by locale — every locale's 404 gets the English title. The page body directly below it is fully localized via `getTranslations('NotFound')` (lines 28-29, keys 'Looks like you are lost' / 'The page you are looking for is not available' / 'returnHome' — all present in all 9 locales), so the mismatch is only in the document title. Same pattern at src/app/[locale]/request-join-partner/layout.jsx:3-4, where `generateMetadata()` returns hardcoded English `title: 'Join as Partner — Macrocare'` and `description: 'Apply to join the Macrocare medical network...'` despite being an async function that could read the locale. Impact is bounded: both routes set `robots: { index: false, follow: false }`, so this affects the browser tab and bookmarks, not search results.

**Failure:** An Arabic visitor hits a dead URL under /ar. The page content renders correctly in Arabic, but the browser tab reads "Page not found | Macrocare" in English, as does the entry if they bookmark it or find it in history.

**Suggested fix:** In not-found.jsx, replace the static `metadata` export with `export async function generateMetadata() { const t = await getTranslations('NotFound'); return { title: t('pageNotFound'), robots: { index: false, follow: false } }; }` and add a `NotFound.pageNotFound` key to all 9 locales. In request-join-partner/layout.jsx, the function is already async — pull the title/description from a translated namespace the same way.

### LOW — generateMetadata builds og:image from partnerDetails.logo without the null guard the render path uses
**`src/app/[locale]/partners/[slug]/page.jsx:49`**

`generateMetadata` interpolates the logo unconditionally: setSeoData(..., `${apiAssetsUrl}/${partnerDetails.logo}?width=1200&format=webp&quality=80`, ...). The render path 46 lines below does it correctly — line 95: `const partnerImageUrl = partnerDetails.logo ? `${apiAssetsUrl}/${partnerDetails.logo}?...` : null;` — and line 167 only emits the itemProp when truthy. When `logo` is null the metadata path stringifies it, producing `https://dashboard.macro.care/assets/null?width=1200&format=webp&quality=80`, which Directus answers with 403. Next.js drops falsy image URLs (`resolveAndValidateImage` returns undefined on a missing url) but the literal string "null" is truthy, so the broken URL is emitted. Verified: 1 of 290 published partners (`life-lab-garden-city`) has a null logo, and https://macro.care/en/partners/life-lab-garden-city serves `<meta property="og:image" content="https://dashboard.macro.care/assets/null?...">` plus the matching twitter:image.

**Failure:** Someone shares https://macro.care/en/partners/life-lab-garden-city on WhatsApp/LinkedIn/X. The crawler fetches the declared og:image, gets HTTP 403, and the link preview renders with no image. Any future partner published without a logo hits the same path.

**Suggested fix:** Reuse the same guard as line 95 in generateMetadata: pass `partnerDetails.logo ? `${apiAssetsUrl}/${partnerDetails.logo}?width=1200&format=webp&quality=80` : defaltSeoImage` so a logo-less partner falls back to the site OG image instead of a 403 URL. The identical pattern is used unguarded in src/app/[locale]/treatments/[treatmentSlug]/page.jsx:37 and :66 for `.image`.

### LOW — Six read routes swallow fetch exceptions with no logging
**`src/app/api/catalogs/route.js:146`**

The `catch` blocks of six API routes return a generic 500 without recording anything: src/app/api/catalogs/route.js:146-151, src/app/api/categories/route.js:92-98, src/app/api/countries/route.js:49-54, src/app/api/districts/route.js:58-63, src/app/api/specialties/route.js:50-55, and src/app/api/partner-plans/route.js:63-69. Each catches `(error)` and never touches it. This branch is exactly the one that fires for DNS failures, the 15 s axios/fetch timeouts against Directus, TLS errors, and connection resets — the transport-level faults you most need a stack trace for. The sibling routes get this right: governorates/route.js:124 and files/route.js:76 both `console.error` the caught exception, and every one of the six already logs the *upstream non-2xx* case (e.g. catalogs/route.js:134), so only the hardest failure mode is silent.

**Failure:** Directus becomes unreachable or starts timing out. /api/catalogs, /api/categories, /api/countries, /api/districts, /api/specialties and /api/partner-plans all begin returning `{"error":"Unexpected error fetching X."}` with HTTP 500. The container logs contain nothing at all for these routes, so there is no way to distinguish a DNS failure from a timeout from a TLS error without adding logging and redeploying — the same blind-debugging situation documented in SSR-FAILURE-FINDING.md.

**Suggested fix:** Add `console.error('<route> fetch failed:', error);` as the first statement of each of the six catch blocks, matching the pattern already used at governorates/route.js:124. Keep the client-facing body generic as it is today.

### LOW — No global-error boundary: a throw in either layout falls through to Next's unbranded default screen
**`src/app/layout.js:87`**

The tree has exactly one error boundary, src/app/[locale]/error.jsx (verified: `find src/app -name 'error*' -o -name 'global-error*'` returns only that file, and there is no loading.jsx anywhere). Per the App Router contract an `error.jsx` does not catch errors thrown by the `layout.jsx` of its own segment, so anything that throws inside `LocaleLayout` (src/app/[locale]/layout.jsx:116-159 — `getTranslations("Common")` at 120, `generateOrganizationSchema`/`generateWebsiteSchema`/`buildSchemaGraph` at 129-131) bubbles past [locale]/error.jsx to the root, where `src/app/layout.js` has no `global-error.js` sibling. The same applies to `RootLayout` itself (`getTranslations` at line 91, `getLocale` at 95, `new URL(siteUrl)` in the metadata export at line 42 if SITE_URL is ever malformed). Given main auto-deploys to production with no CI gate and no staging mirror, this is the failure mode most likely to be seen by a real visitor.

**Failure:** A bad deploy makes `getTranslations("Common")` throw inside LocaleLayout (missing/corrupt locale JSON, or a next-intl config error). [locale]/error.jsx cannot catch it because it is the same segment's layout; with no global-error.js the visitor gets Next's built-in error page — unstyled, English-only, light-mode, no Macrocare branding, no recovery link — on every route of the site.

**Suggested fix:** Add src/app/global-error.js as a client component rendering its own `<html>`/`<body>` with the same self-contained 9-locale COPY table already present in src/app/[locale]/error.jsx (lines 11-21), so a root/locale-layout failure still renders branded, localized, theme-aware recovery UI.

