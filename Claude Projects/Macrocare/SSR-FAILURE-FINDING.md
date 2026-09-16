# Six page types didn't server-render in production — solved

_2026-08-03. **Fixed and verified live.** Kept as a record because the failure mode was subtle
and the diagnosis method is reusable._

## The symptom

Partner detail, treatment detail, treatment category, destination detail, terms and privacy
returned **500** whenever the route-level `loading.jsx` preloaders were absent — while the
identical build returned 200 with complete HTML locally, and CI was green.

With the preloaders present the pages returned **200 containing only a spinner**: the Suspense
fallback is flushed before the render fails, so the status can no longer change. That masked the
failure completely — those pages had been reaching visitors via client-side rendering only, and
serving no real HTML to anything that doesn't execute JavaScript.

It was also the true cause of the long-documented soft-404.

## The cause

```
ERR_REQUIRE_ESM: require() of ES Module @exodus/bytes/encoding-lite.js
from html-encoding-sniffer/lib/html-encoding-sniffer.js not supported
```

`HtmlContentRenderer` → `isomorphic-dompurify` → `jsdom@29.1.1` →
`html-encoding-sniffer@6` → `@exodus/bytes`, which is **ESM-only**.

Node gained `require(esm)` in **22.12**, and both packages say so:

| package | requires | production had |
|---|---|---|
| `jsdom@29.1.1` | `^20.19 \|\| ^22.13 \|\| >=24` | **v22.11.0** ✗ |
| `html-encoding-sniffer@6` | `^20.19 \|\| ^22.12 \|\| >=24` | **v22.11.0** ✗ |

`npm install` only *warns* on unmet `engines`, so it installed cleanly and failed at render time.

This explains every observation:

- The failing routes are **exactly** those whose tree reaches `HtmlContentRenderer` — terms and
  privacy via `ContentPages`, treatment detail via `CatalogDetailTap`, plus partner, category and
  destination detail. The per-city page doesn't use it, and rendered fine throughout.
- It never reproduced locally: this machine runs **v22.23.1**, where `require(esm)` works.
- The page modules imported and executed fine. The throw happens later, when React renders the
  tree and the client component's module graph is finally loaded.

## The fix

```json
"overrides": { "jsdom": "^26.1.0" }
```

jsdom 26 needs only Node ≥18 and depends on `html-encoding-sniffer@4` → `whatwg-encoding`
(CommonJS), so `@exodus/bytes` leaves the dependency tree entirely and the failure cannot recur
on any supported Node.

`isomorphic-dompurify` declares `jsdom ^29.1.1`, so this pins outside its stated range. DOMPurify
only uses `new JSDOM('').window`, which is stable across these majors; sanitisation was verified —
script tags and `onerror` handlers stripped, markup and links preserved.

**Better long-term fix:** raise Node to ≥22.13 in the EasyPanel build config, then drop the
override. `engines.node` and `.nvmrc` are set in the repo, but EasyPanel pins Node itself and
ignores both.

## Verified live

- All six routes return 200 with real server-rendered HTML — `h1=1`, `main=1`, 3 tab panels on
  treatment detail.
- Route-level preloaders removed; that change finally stuck.
- Unknown slugs return **hard 404s** — soft-404 closed.
- 20/20 page types healthy across en/ar/de.

## A second bug, found in passing

The error buffer caught a live request to `/en/public/suppliers/baheya-hospital` — a legacy URL
shape still being crawled — throwing `useCountry must be used within a CountryProvider`.

`src/app/not-found.js` rendered `<Navbar />` (which contains `RegionPicker` → `useCountry()`)
outside `CountryProvider`; the provider only wrapped `<FloatedWhatsapp />`. So **any
locale-prefixed URL matching no route returned 500 instead of 404**. Google reads a 500 as "retry
later" and keeps the URL indexed; a 404 retires it. Fixed, and that URL now returns 404.

---

## How it was diagnosed — the part worth reusing

Four probes, each deployed and read from outside, each eliminating a layer:

1. **Data layer.** Ran the failing pages' exact Directus queries from inside the container. All
   six returned 200. That killed the leading hypothesis (the WAF blocking the container's IP)
   outright — it had been my best guess and it was wrong.
2. **Page modules.** Imported the actual page modules and invoked `generateMetadata` and the
   default export inside a try/catch. All clean — so the failure was in rendering the returned
   tree, not in producing it.
3. **Static comparison.** Diffed the imports of the six failing pages against the working ones.
   No single shared component explained it, which is what pushed the search to the module graph.
4. **`onRequestError`.** Next calls this hook with the real server error. Buffering the last 25 in
   memory and exposing them on a temporary endpoint gave the stack trace — **without touching
   production behaviour**, because the error was already happening behind the 200.

Step 4 is the one to remember: when a route fails server-side but returns 200, `onRequestError`
plus an in-memory buffer makes the error readable without log access and without risk.

**What cost the most time** was trusting a local production build. `.env` sets
`APP_ENVIRONMENT=development`, so `next start` locally still skipped `StructuredData` and GA —
and even after correcting that, the Node version difference meant local could never reproduce it.
A local production build is not a production test.

The diagnostics were removed once the cause was found (`75f5e94`).
