# Edge Geolocation Greeting — POC Design

**Date:** 2026-06-23
**Status:** Approved, ready for implementation plan
**Target deployment:** Vercel (Edge Runtime)

## Goal

A very simple proof-of-concept demonstrating **Vercel edge architecture**. The app
detects the visitor's geographic location at the nearest Vercel Point of Presence
(PoP) and renders a personalized greeting — e.g. "👋 Hello from Cairo, Egypt 🇪🇬" —
with effectively zero added latency. The point is to show code running *physically
close to the user* using Vercel's edge primitives.

## Non-Goals (YAGNI)

- No database, no auth, no user accounts.
- No automated test suite — manual verification only (this is a POC).
- No A/B testing, feature flags, or edge data stores (Edge Config / KV).
- No client-side browser geolocation prompt.

## Architecture

```
Request ──▶ [Edge Middleware]            ← runs at nearest Vercel PoP
                 │ reads geolocation(request): country, city, region, lat/lng
                 │ injects x-geo-* headers onto the request
                 ▼
            [Edge Server Component page]  ← runtime = 'edge'
                 │ reads x-geo-* headers
                 ▼
            Rendered HTML:
              "👋 Hello from Cairo, Egypt 🇪🇬"
              + raw edge-data panel
              + one-line "what's happening at the edge" explainer
```

Everything runs on the **Edge Runtime** (V8 isolates at Vercel's global PoPs) — no
Node.js serverless functions, no client-side geolocation.

### Why Edge Middleware (chosen over reading headers directly in the page)

Middleware is the signature Vercel edge primitive. Using it tells the complete edge
story — interception at the PoP, then edge-rendered output — rather than just reading
a header. The extra file is the educational payload, not bloat. Clean separation of
concerns: middleware = "detect," page = "present."

## Components / Files

| File | Responsibility |
|------|----------------|
| `middleware.ts` | Reads geolocation via `geolocation(request)` from `@vercel/functions`. Injects `x-geo-country`, `x-geo-city`, `x-geo-region`, `x-geo-latlng` request headers. Matcher excludes static assets (`_next`, favicon, etc.). |
| `app/page.tsx` | Edge Server Component (`export const runtime = 'edge'`). Reads `x-geo-*` headers via `next/headers`, derives a flag emoji from the country code, renders the greeting, a raw-data panel, and an explainer line. |
| `app/layout.tsx` | Root layout + polished styling (the "polished single page" scope). |
| `app/globals.css` | Minimal styling for a clean, centered, presentable page. |
| `package.json` | Next.js App Router deps + `@vercel/functions`. |
| `next.config.js` | Standard App Router config. |

## Data Flow & The Local-Dev Problem

Vercel's geolocation headers are **only populated on Vercel's network**. When running
locally (`next dev`), they are empty. The app therefore falls back to a sensible
default such as:

> "🌐 Localhost — deploy to Vercel to see real geolocation"

This fallback is itself part of the demo: it makes the edge-vs-local distinction
visible and explains *why* the data is only present in production.

### Flag emoji derivation

A two-letter ISO country code (e.g. `EG`) maps to its flag emoji by offsetting each
letter into the Unicode regional-indicator range. Unknown/missing code → globe (🌐).

## Error Handling

- Missing or empty geolocation headers → graceful fallback string, never a crash.
- Unknown / malformed country code → globe emoji instead of a flag.
- Middleware failure must never block the request (defensive defaults only).

## Testing / Verification (manual)

1. **Local:** run `next dev`, load the page, confirm the localhost fallback renders.
2. **Production:** deploy to Vercel, load from a phone/VPN in different regions and
   confirm the greeting reflects real geolocation and the raw-data panel populates.

No test framework is included, consistent with the POC scope.

## Deployment

- Push to a Git repo connected to Vercel (or `vercel deploy`).
- Zero config beyond the Next.js defaults — middleware and the edge page deploy to
  the Edge Runtime automatically.
