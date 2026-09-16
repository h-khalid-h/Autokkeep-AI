# Macrocare Mobile — Execution Plan

## 0. One correction that changes the shape of the plan

Several findings assert that a locale-file edit reaches the shipped v1.2.7 binary. It does not. `lib/main_production.dart:43` sets `path: 'i18n'` and `pubspec.yaml:121` declares `- i18n/` as a bundled asset, so every string in `i18n/en.json` and `i18n/ar.json` is compiled into the binary. **Renaming "Providers" to "Partners" requires a store release.** Treat NIA-03, NIA-05, NIA-06, NIA-09 and I18N-08 as release-gated string work, not as hotfixes.

That leaves exactly three levers that reach installed users without a release: **Directus permissions, Directus flows, and website copy.** Everything cheap and instant lives there, so the plan front-loads it.

Also note `fallbackLocale: Locale(val ?? "en")` at `main_production.dart:44` — the saved language is being passed as the *fallback*, not the start locale. Fix it in the same pass as I18N-01.

---

## 1. Release model

| Train | Reaches | Cadence |
|---|---|---|
| **Backend** (Directus schema, permissions, flows) | 100% of installed base, immediately | continuous |
| **Website** (`macrocare-next`) | ~90% of traffic, immediately | continuous |
| **Release A — hotfix** (v1.3.0) | updaters only; forced via `lib/pages/updateAppPage` | week 3 |
| **Release B — continuity** (v1.4.0) | updaters only | week 8–10 |
| **Release C — performance/IA** (v1.5.0) | updaters only | week 14+ |

Every schema change below is **additive only**. No field is renamed or dropped while v1.2.7 is in circulation. Contract steps are listed but explicitly scheduled after the old binary ages out — do not run them early.

---

## 2. Phase 0 — Monday to Friday, week 1. No app release.

**0.1 — Close the cross-patient health-data hole (SEC-04, P0, backend only, hours).**
In policy `Patient Policies` (`1ebb860b-406e-48b8-ad20-c61d2ff22a33`), collection `junction_directus_users_chronic_diseases` currently has read/update/delete unfiltered. Apply the filter the sibling collections already use:
`{"_and":[{"directus_users_id":{"_in":["$CURRENT_USER","$CURRENT_USER.relatives.relative.id","$CURRENT_USER.relatives.user.id"]}}]}`
and restrict `create` to the same set. On `bookings_medical_records`, copy the existing `update` filter onto `read`. The app only ever queries its own rows, so no client breaks. **Do this first — it is the only P0 that needs nothing but a policy edit.**

**0.2 — Stop internal staff comments reaching patient devices (PG-03, backend half).**
Patient-facing notifications currently share the `directus_notifications` table with admin-console @-mentions. Until the app-side filter ships in Release A, tighten the Patient policy read on `directus_notifications` so notifications whose `collection` is not in the patient-owned set (`bookings`, `medical_records`, `relatives`, `addresses`) are not readable. That kills the leak on shipped binaries today.

**0.3 — Make the website's app promise true by making it smaller (CP-3, P1, website, hours).**
`src/Components/RequestQuotation/Complete.jsx:40-52` and the `Common.OurAppAllowsPatients` key in all nine files under `locales/` promise an AI-powered nearest-provider app with instant chat. None of that exists. Rewrite the key in `{ar,de,en,es,fr,it,pl,ru,tr}.json` to describe what the binary does — keep your medical records, track your request, reach the care team — and delete the AI and proximity claims from the feature grid at `src/Components/app/PageContent/PageContent.jsx:108-127,196-206`. Same discipline already applied on that screen when the "quote in 5 minutes" promise was pulled (see the comment at `Complete.jsx:19-29`). This is the highest value-per-hour item in the whole plan: it is shown at the highest-intent moment, to 90% of traffic, and it stops the app from being installed on a false premise.

**0.4 — Start the Android key rotation clock (SEC-02, P0, ops).**
`android/app/build.gradle:40-47` reads a keystore committed at `android/keystore/keystore`, with the password in the file, plus `private_key.pepk` (the Play App Signing export). Generate a new upload key, open a Play App Signing key-upgrade request, move credentials to `android/key.properties` read via `Properties()`, add `android/key.properties` and `android/keystore/` to `.gitignore`, and purge both blobs from history with `git filter-repo`. Start now because Google's rotation is not instant and Release A must be signed with the new upload key.

**0.5 — Tighten the public `inbox` read.** Nothing in the app or the site reads `inbox` as an anonymous user. Reduce the Public policy on `inbox` to create-only.

---

## 3. Phase 1 — The spine: `inbox.patient`. Weeks 1–3, backend only.

This is the keystone. CP-1, PG-02, PG-04, DATA-07 and NIA-01 are five descriptions of the same missing edge: **there is no link between a website enquiry and an app account**, and the only thing pretending to be one is the audit column `user_created`, overwritten by the Directus flow "Link to User 2" (`b8ff4964-1093-479e-889c-04110be217d0`, operation `item_update_g7y43`). Nothing downstream in this plan works until this exists.

**1.1 Add the field.** `inbox.patient` — M2O → `directus_users`, nullable, `one_field: enquiries`. Do **not** overload `user_created`.

**1.2 Change the flow.** Repoint `item_update_g7y43` from `user_created` to `patient`.

**1.3 Backfill and repair.** Move the value from `user_created` to `patient` on the ~43–44 rows the manual flow rewrote; restore `user_created` to the Website API token id where `form` indicates a site submission. Then backfill the remainder by exact match on normalised phone (`inbox.country_code` + `inbox.phone_number`) then verified email.

**1.4 Grant one narrow read.** Patient policy, `inbox`, read, filter `{"patient":{"_eq":"$CURRENT_USER"}}`, with an **explicit allow-list of fields**: `id, status, form, date_created, message, treatment_date, destination, partner, catalogs`. Deliberately exclude `assigned_to`, `code`, `utm`, `source_url` and every `partner_*` staff column. Permissions are per-field and one denied field 403s the entire query — so the app's `fields=` list must be generated from this allow-list and nothing else. Write the allow-list down in the repo next to `lib/constants.dart` so the two never drift.

**1.5 Claim on signup.** On successful registration/OTP verification, claim unlinked `inbox` rows whose verified phone or email matches the new account.

**1.6 Make lead-derived accounts inert (PG-04).** Accounts minted by the link flow have no password and currently block the real person from registering. Add a `provisional` boolean (or a distinct status) so they never appear in @-mention autocomplete, and — in Release A — make a 400 from `/auth/otp/request` offer a one-tap "Set your password" that calls `/auth/otp/request-password-reset`.

**1.7 Patient-facing status events (PG-07, backend half).** Add an `inbox.items.update` flow mirroring the existing bookings flow: on a status transition, push via OneSignal to `inbox.patient.id`. Write patient-safe copy per status now — a grey chip reading `pending` is not a product. Rename the `inbox.status` label "Lead Generation" to "New enquiry" while in there; it is a label change, not a value change.

**Exit criterion for Phase 1:** `GET /items/inbox?filter[patient][_eq]=$CURRENT_USER&fields=<allow-list>` returns rows for a real test patient, with a Patient-role token, and 403s for any other user's id. Verify with curl before a single line of Dart is written.

---

## 4. Phase 2 — Release A (v1.3.0). Weeks 2–4. Forced update.

Ship as one train; every item is small and independently testable.

**Security (must ship together):**
- **SEC-01 (P0):** delete `HttpOverrides.global = MyHttpOverrides();` from `lib/main_production.dart:26` (and the staging/dev entrypoints) and delete `lib/helpers/httpHelper.dart`. Both `dashboard.macro.care` and `dev-dashboard.macro.care` serve valid certificates; nothing depended on the bypass. Until this ships, all patient traffic is MITM-able — which is why Release A is a forced update via the existing `flutter_in_store_app_version_checker` gate.
- **SEC-03:** stop putting the session token in URLs (`lib/services/profileService.dart:86-93`). Use `httpHeaders:` on `CachedNetworkImage`, `headers:` on `Image.network` and `SfPdfViewer.network`, `Options(headers:)` on Dio. Replace the `w3schools.com` avatar fallback at `profileService.dart:88`, `menuController.dart:82`, `menuProfileHeadline.dart:48` with the bundled `images/icons/avatar.png`.
- **SEC-09:** sanitise the download filename in `android/app/src/main/kotlin/.../MainActivity.kt:68-76` (`File(fileName).name`, canonical-path containment check); drop `requestLegacyExternalStorage` and the storage permissions.
- **SEC-08:** point `lib/main_staging.dart:46-47` at `KApiDevUrl`; force `logRequest = false` whenever `kReleaseMode`; add `android:allowBackup="false"`; cap the log table at ~200 rows.
- **SEC-07:** gate `setUserPersonalDetails` (`lib/services/oneSignal/one_signal_services.dart:36-60`) behind an explicit opt-in defaulting off; send only the Directus UUID as external id.

**Stability (each one is a broken flow today):**
- **DATA-01 / SEC-06:** `genius_api_manager/lib/networking/api_manager.dart:511-518` wipes the whole secure store on any 403 — meaning one Directus field-permission edit logs out every installed app, and Phase 1's permission work would have triggered it. Clear only on 401, only on `TOKEN_EXPIRED`/`INVALID_CREDENTIALS`, target the three token keys, and clear `kKeyIsLoggedIn` in the same routine.
- **DATA-03:** multi-file medical-record upload (`lib/services/medicalRecordService.dart:112-121`) attaches zero files or throws and hangs the save button. Normalise `response.data['data']` to a list; reset `saveLoading` in a `finally`.
- **DATA-02:** `lib/services/notificationService.dart:31-37` appends the id after the query string and always 403s. Use `getOne(id, endPoint: "/notifications", params: …)` or drop the fetch.
- **DATA-04:** parse `expires` from login/refresh instead of the hardcoded 12 minutes at `lib/serviceManager/apiService.dart:70-73`; return null rather than the stale token on a failed refresh.
- **PG-03 client half:** filter `NotificationService.getAllNotifications` with `?filter[collection][_in]=bookings,medical_records,relatives,addresses`.
- **PG-09:** delete the `requestLog` route (`lib/navigation/app_router.dart:608-609`) or flavour-gate it; fix the booking flow's Firebase operand to `{{user_info.user.fcm_token}}` and `data.item` to `{{$trigger.keys[0]}}`, or drop the Firebase step and rely on OneSignal.
- **I18N-05:** apply `.replaceArabicNumber()` at registration (`registrationController.dart:114`), OTP (`otp_verification_controller.dart:107`) and reset-password, not only at login — better, attach a `TextInputFormatter`. Anyone who registered with Arabic-Indic digits is currently locked out permanently; have the backend try both forms on login until the fix propagates.

**Free performance (no risk, same train):** PERF-02 (single reused `http.Client` at `api_manager.dart:41`), PERF-03 (decode once), PERF-05 (delete the three `Future.delayed` sleeps in `splashController.dart:19` and move `checkUpdate()` off the critical path with a 3s timeout).

**Strings, now that we accept they need a release:** NIA-03 (`Providers` → `Partners`/`الشركاء` in both locale files, value change only — do not rename the key while v1.2.7 lives), NIA-05 (`stringsConstants.dart:359` — the name field rejects with "Enter valid phone number", untranslated), NIA-06 (add `poly_clinic` and `medical_tourism_agency` keys so the header stops rendering "About our medical_tourism_agency"; delete the `""` key), NIA-09 (add `Download`, `Request now`, `Hour/s`), I18N-08 (the Arabic share message at `menuPage/widgets/menuListWidget.dart:74` points at the retired Healsy App Store listing). Add a CI parity test mirroring the website's `tests/locale-parity`.

**First read of `inbox` (small, high symbolic value):** with Phase 1 live, add an `InboxService` and a single "Your requests" list that unions `inbox` and `bookings`. Even unstyled, this is the first time an app install pays the enquirer back.

---

## 5. Phase 3 — Backend for the thing that justifies the install. Weeks 4–8, parallel with Release A QA.

**PG-01 — build the care-team thread.** There is no chat. `ServiceType.instantChat` is a three-page form that ends by ejecting the patient into WhatsApp (`lib/widgets/requestWidgets/lastRequestInnerWidgets/lastRequestDateWidget.dart:31-49`), and it is the single most-requested service. Additively create:

- `conversations` — `uuid`, `subject`, `status`, `kind`, nullable FKs `inbox`, `booking`, `user`.
- `messages` — `uuid`, `conversation` FK, `author` → `directus_users`, `body`, `attachments` M2M → `directus_files`, `read_at`.
- Patient policy: read both, filtered `conversation.user = $CURRENT_USER`; create on `messages` restricted to `body`, `attachments`, `conversation`.
- Flow on `messages.items.create` → OneSignal push to `conversation.user.id` when the author is staff. Same pattern as the existing booking-status flow.
- Auto-open a conversation on every `bookings` create and every `inbox` create.

The backend can be exercised entirely by curl and the Directus admin UI before any Flutter work starts. **Ship the staff side first** — the care team answering in Directus is useful even before the app can display it.

**PG-05 — the handoff.** Two parts, different lifetimes:
1. *Works for everyone, including never-updaters:* `inbox.code` already exists and is populated by the "[Inbox] Give code to each inbox" flow. Show it on the website's completion screen and add a "Have a code from our website?" field on the app's first screen. This is the only handoff mechanism that helps the 1.2.7 installed base.
2. *Release B:* `applinks:macro.care` in `Runner.entitlements`, a `VIEW`/`BROWSABLE` intent-filter in `android/app/src/main/AndroidManifest.xml:26-34`, `public/.well-known/apple-app-site-association` and `assetlinks.json` in `macrocare-next`, `install_referrer` on Android, `app_links` wired into the existing `go_router`.

---

## 6. Phase 4 — Release B (v1.4.0), the continuity app. Weeks 8–12.

**IA re-cut (PG-08, NIA-04).** `lib/pages/mainPage/controller/main_controller.dart:16-22` currently puts ambulance dispatch to a saved home address in the centre tab — a domestic-Egypt feature — next to a tab mislabelled "Providers", while the only continuity screen is two taps deep behind "More" and login-gated. New tabs: **My care** (union of `inbox` + `bookings`, default when a linked row exists) / **Messages** / **Records** / **Partners** / **More**. The home hero (`lib/pages/homePage/homePage.dart:65`) becomes a case card: current stage from `inbox.status`, coordinator from `inbox.assigned_to`, next action. The catalogue stays reachable, just not first. Emergency moves behind a country gate — surface it only where Macrocare actually dispatches.

**Thread UI.** Replace `ServiceType.instantChat` with a route into the conversation. Keep WhatsApp as a secondary escape hatch, not the destination.

**Human status copy.** "We're gathering quotes from 3 hospitals" beats a chip labelled `pending`. Per-status sentences for all 11 `inbox` stages, not the 4 booking states.

**Buyer ≠ Beneficiary (NIA-08).** `KOrdersFields` (`lib/constants.dart:89`) fetches neither `user` nor `requested_by`, so two bookings for two different people are indistinguishable. Extend to `user.first_name,user.last_name,requested_by.first_name` (verify each field is granted first — one denial 403s the query), add `beneficiaryName` to `Order`, render "For: {name}" in `orderItemWidget`. Set `requested_by` unconditionally to the authenticated user so "who paid" becomes answerable.

**PG-07 client half.** Remove `status` from the Patient policy's `bookings` update field list — patients can currently write their own ops status — and add a patient-writable `cancellation_requested` boolean with a flow behind it. `OrderService.cancelOrder` is the only caller.

---

## 7. Phase 5 — Release C (v1.5.0) and the Kind generalisation. Weeks 12+.

**Performance, in ratio order:**
- **PERF-01 (P1):** every remote image is fetched full-resolution — 400 KB PNGs into 156×195 pt tiles, e.g. `lib/pages/homePage/widgets/homeTreatmentItemWidget.dart:56`. Add `assetUrl(id, {w})` next to `KApiAssetsUrl` (`lib/constants.dart:22`) emitting `?width=…&format=webp&quality=80`, route every call site through it, and pass `memCacheWidth:`. Directus already serves the transform; zero backend work.
- **PERF-06:** drop `catalog.partners.price` from `KCategoriesFields` (`lib/serviceManager/queryParams/categories_query_params.dart:25`) — the model discards it — and add `deep[catalog][_limit]=1`. Home currently downloads 765 partners and 56 catalog items to render 4 tiles.
- **PERF-07:** re-encode the 8 onboarding PNGs (4.5 MB, 1720×3728) as WebP; pass `cacheHeight:`; hoist the card list out of `build`.
- **PERF-08:** delete 96 unreferenced images and the commented block at `lib/services/medicalTourismPlaceService.dart:28-70` that keeps them "referenced"; remove eight zero-import dependencies from `pubspec.yaml`.
- **PERF-09 / I18N-07:** the font weight map in `pubspec.yaml:128` is wrong, so `FontWeight.bold` resolves to the Medium file — nothing in the app has ever rendered bold. Fix the declarations and build `ThemeData` per-locale so Arabic gets Almarai outside `TextWidget`; delete the `'Roboto'` pin at `destinationsDetailsDescriptionWidget.dart:29`.

**Catalogue correctness:**
- **NIA-07 / CP-5:** the Treatments carousel queries `/items/categories` with no Kind filter, so 8 published `listing`-kind categories ("Medical asset — for sale", "Project seeking funding") are one catalog row away from appearing in the patient app. Fetch `catalog_kinds?filter[is_app_visible][_eq]=true` once at launch and filter categories, catalog, partner-details and treatment-hospitals queries by that set — `is_app_visible` already ships and is read by nobody. Belt and braces: a negative `_nin` rule, per the shipped `catalog` pattern, so a new Kind is safe by default. Because v1.2.7 will keep leaking, add a Kind-scoped filter on the app's read policy too.
- **DATA-05:** every partner query ignores `visible_on`/`channels`, so ~105 partners the business never published to the app are listed. Add `filter[visible_on][channels_id][_eq]=<APP_CHANNEL_ID>` to the partner list, medical network, treatment hospitals and partner details queries (`lib/serviceManager/queryParams/partnersQueryParams.dart:12-21`), and lift the channel id out of `lib/models/createNewOrderModel.dart:66` (`02f1515f-104a-4070-877b-c888bce72799`) into one `AppChannel` constant used by reads and writes.
- **DATA-08:** `lib/models/medicalRecordCategoryModel.dart:30-34` uses `'Other'`; the schema's choice is `'other'`, so the tab can never return a row and app-written records fall outside the choice list. Normalise existing rows and filter `_in=other,Other` until v1.2.7 ages out.

**Origin-country awareness (DATA-09, I18N-02, I18N-04).** `kCurrentCountryCode = "EG"` is a hardcoded mutable global (`lib/constants/globalConstants.dart:7`) and the country/currency header code at `apiService.dart:384-406` is dead. Capture origin country from the claimed `inbox` row (Phase 1) or the profile, persist to `kKeyCountryId`/`kKeyCurrency`, move it onto `AppSettingsController` beside `_currency`, and make it load-bearing in destination and partner queries. Additively add `locale` and `country_of_residence` to `bookings` and send them from `NewOrder.toJson()`. Send `language` on `/auth/otp/signup` — 553 of 597 users have no language on file.

**I18N-01:** the CMS and website ship 9 locales, the app ships 2. Add `tr/ru/pl/it/fr/de/es` under `i18n/`, extend `supportedLocales` in all three entrypoints, set `useFallbackTranslations: true`, move the saved preference to `startLocale`, and replace the `== 'en' ? 'en-US' : 'ar-SA'` ternary in `AppSettingsController.getLanguageName:83` with a real nine-code map so the deep filters address translations that already exist.

**Kind generalisation (backend, additive).** The `catalog_kinds` + `categories` + `categories_kinds` pattern does generalise, and both `partners` and `inbox` need it:
- `partner_kinds` (slug, translations, `is_app_visible`, `sort`) + `partners.kind`, seeded from today's `partners.type` values. This kills the hardcoded Dart list at `lib/models/partnersTypesModel.dart:7-22` (two chips resolve to zero partners; five published partners are unreachable) and the parallel 14-value registry at `macrocare-next/src/utils/partnerTypeRegistry.js:28-43`. Keep `partners.type` populated through the expand phase — v1.2.7 reads it.
- `inbox_kinds` + `inbox.kind`, seeded by mapping today's `inbox.form` values (975 `book_partner`, 657 `contact_us`, 312 `request_quotation`, …) onto kinds. `form` stays.
- Reuse `categories` across both via new `categories_kinds`-style junctions; conditions as negative `_nin` rules so a new Kind is excluded only where it must be.

---

## 8. Business decisions for the owner — not engineering tasks

1. **Does the app keep Emergency at all?** Ambulance dispatch to a saved home address is a domestic Egypt product sitting in the centre tab of a medical-*travel* continuity app. Keep-and-gate, or remove.
2. **What does an empty `visible_on` mean?** 98 partners have none. Until "empty = all channels" or "empty = no channels" is decided server-side and backfilled, the DATA-05 filter cannot ship safely.
3. **Rebrand the Play listing.** `com.macrocare.healsy` is the retired brand. The bundle id cannot change without a new listing and losing installs and reviews. Decide: live with it, or start a new listing.
4. **Is the WhatsApp handoff a stopgap or the strategy?** If the care team will not answer an in-app thread within business hours, PG-01 builds an empty room. Phase 3 assumes an owner commitment to staff it.
5. **`services` (3 rows) vs `catalog.kind='app_service'` (18 rows)** are two rival definitions of the same word; `services` is unreachable from `bookings`. Confirm it is dead so it can be deprecated.
6. **`opportunity_catalog` vs `categories`** carry byte-identical slugs (`asset-sale`, `asset-rent`, `project-seeking-fund`, …) and all 5 `partners_opportunities` rows set both. Pick one axis.
7. **`partners.parent` is being used for two different relations.** `almehwar-hospital` (type=hospital) has parent `prof-ahmed-abdelaziz` (type=doctor) — that is "this doctor practises here", which is what `partners_doctors` is for, not a Branch. `life-lab-garden-city` has `type=NULL`. Three rows to correct, but the rule needs an owner decision first.
8. **"Lead" has no extension in the data.** `converted_at` and `assigned_to` are null on 0/2,058 rows; 1,682 (81.7%) never left triage. Either the qualification step gets recorded, or "Lead" is retired as a term.
9. **Keystore rotation** (0.4) has a Play-side approval step and a small risk window. Owner sign-off before the force-push that rewrites history.

---

## 9. Dependency graph, condensed

```
0.1 SEC-04 ─┐
0.3 CP-3   ─┼─ independent, ship week 1
0.4 SEC-02 ─┘
1.1–1.5 inbox.patient ──┬── 1.7 status notifications
                        ├── Phase 2 "Your requests" list
                        ├── Phase 3 conversations (inbox FK)
                        ├── Phase 4 My care tab + case card
                        └── Phase 5 origin country capture
DATA-01 (403 wipe)  ──── MUST precede any Patient-policy field change
                         reaching production, or Phase 1 logs everyone out
SEC-02 keystore     ──── MUST precede Release A signing
PG-05 claim code    ──── needs 1.1 only; ship with Release A
Deep links          ──── Release B
```

**The one non-obvious ordering constraint:** DATA-01 must ship, or be worked around, before Phase 1's permission edits land in production. `api_manager.dart:511-518` clears the entire secure store on any 403, and adding a field-scoped `inbox` grant is exactly the kind of edit that produces a 403 on an unrelated query. Sequence Phase 1's *permission* step behind Release A's rollout, or stage the grant so no existing app query can 403.

---

## 10. Monday morning — first five tasks

1. Apply the `junction_directus_users_chronic_diseases` and `bookings_medical_records` filters in the Patient policy. Verify with a Patient-role token that another user's rows 403. (backend, hours)
2. Open the Play App Signing key-upgrade request and generate the new upload key. (ops, blocks Release A)
3. Rewrite `Common.OurAppAllowsPatients` in all nine `macrocare-next/locales/*.json` and strip the AI/proximity claims from `PageContent.jsx`. Ship it. (website, hours)
4. Create `inbox.patient`, repoint flow `b8ff4964-1093-479e-889c-04110be217d0` operation `item_update_g7y43`, and write the backfill script — run it against a copy first, and reconcile the 43 rows whose `user_created` was overwritten. (backend, 2 days)
5. Open the Release A branch with SEC-01 (delete `HttpOverrides.global` and `lib/helpers/httpHelper.dart`) and DATA-01 (403 no longer wipes the store) as the first two commits, so the security fix is in the pipeline from day one.