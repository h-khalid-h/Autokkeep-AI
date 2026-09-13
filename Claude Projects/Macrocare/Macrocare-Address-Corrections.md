# Macrocare — contradictory partner addresses, measured 2026-09-13

Read-only measurement against production (`dashboard.macro.care`, admin token from the
Keychain, nothing written). Of **788 published partners, 2** carry an address whose
`district` belongs to a different governorate than the address's own `governorate`.
The open-items note said eight; six have since been corrected upstream.

The Corebase ingest refuses both links (the contradiction guard leaves the provider
unplaced), which is why `/areas/al-zahra/*` and `/destinations/jeddah/*` are the four
production-parity failures that remain. The fix is in production's CMS, one PATCH each.
**Apply only with Hassan's go-ahead** — `main`-style rule: production writes need
explicit confirmation.

## 1. saudi-german-health-jeddah — address `f6b5f62c-9f10-4f79-8746-575704afd03e`

- district: `e318b007-96af-402f-a93a-d14b63b03bce` = **Al Zahra**, which belongs to **Cairo**
- governorate: `c69ca94c-27b8-4a88-9909-37a96fbf57e3` = **Jeddah**
- Production has **no** Al Zahra district under Jeddah, so the honest fix is to drop the
  Cairo district and keep the governorate the hospital is actually in. Creating a
  Jeddah "Al Zahra" district is an operator decision about geography, not a repair.

Payload (`address-fixes/sg-jeddah.json`; rollback in `address-fixes/ROLLBACK-sg-jeddah.json`):

```json
{"district": null}
```

```bash
curl -sg -X PATCH -H "Authorization: Bearer $(security find-generic-password -s macrocare-directus -w)" -H "Content-Type: application/json" -d @address-fixes/sg-jeddah.json "https://dashboard.macro.care/items/addresses/f6b5f62c-9f10-4f79-8746-575704afd03e"
```

Rollback: `{"district": "e318b007-96af-402f-a93a-d14b63b03bce"}`.

## 2. prof-dr-ehab-el-refai — address `a757ee31-2774-4d24-b7b2-06cae763e960`

- district: `86d1ee6c-0ce4-4ec0-95be-42b725fcd8c1` = **Dokki**, filed under **Cairo**
- governorate: `bc8e5376-17b0-4813-9c6b-3bc222f0be5a` = **Giza**
- Dokki is in Giza, and production ALSO holds a published Dokki district under Giza:
  `a8ae1240-3150-48e3-a791-d150706601d3` (slug `dokki`). The address should point at
  that one. (That production carries two Dokki districts, one under Cairo, is a second
  data-quality item; other addresses may use the Cairo one, so it is not deleted here.)

Payload (`address-fixes/ehab-dokki.json`; rollback in `address-fixes/ROLLBACK-ehab-dokki.json`):

```json
{"district": "a8ae1240-3150-48e3-a791-d150706601d3"}
```

```bash
curl -sg -X PATCH -H "Authorization: Bearer $(security find-generic-password -s macrocare-directus -w)" -H "Content-Type: application/json" -d @address-fixes/ehab-dokki.json "https://dashboard.macro.care/items/addresses/a757ee31-2774-4d24-b7b2-06cae763e960"
```

Rollback: `{"district": "86d1ee6c-0ce4-4ec0-95be-42b725fcd8c1"}`.

## After applying

1. Re-read both rows and confirm `district` matches the payload.
2. The revalidate Flow refreshes the live pages within seconds; check
   `/en/partners/saudi-german-health-jeddah` and `/en/partners/prof-dr-ehab-el-refai`.
3. In Corebase: `npm run read:source -- --only macrocare.directus` then `npm run ingest`
   — the contradiction guard stops logging these two and the provider lands in Jeddah /
   Giza; the four remaining parity failures should clear on the next full sweep.
