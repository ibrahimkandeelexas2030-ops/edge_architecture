# Edge Geolocation Greeting Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Next.js App Router POC that detects a visitor's location at the Vercel edge and renders a personalized greeting, deployable to Vercel with zero config.

**Architecture:** Edge Middleware reads Vercel geolocation at the nearest PoP and injects `x-geo-*` request headers. An Edge-Runtime Server Component reads those headers and renders the greeting, a raw-data panel, and an explainer. Everything runs on the Edge Runtime — no Node serverless, no client-side geolocation.

**Tech Stack:** Next.js 15 (App Router), React 19, TypeScript, `@vercel/functions` (for `geolocation()`).

## Global Constraints

- **Runtime:** All request-handling code runs on the **Edge Runtime** (`export const runtime = 'edge'`); middleware is edge by default.
- **No automated tests:** Verification is manual (`next dev` + deploy), per the spec's non-goals. Each task ends with an observable check.
- **Graceful fallback:** Geolocation headers are empty locally. Code must never crash on missing data — always fall back to a localhost/globe default.
- **Header names (exact, verbatim):** `x-geo-country`, `x-geo-city`, `x-geo-region`, `x-geo-latlng`.
- **No extra dependencies** beyond those listed in Task 1 (YAGNI: no DB, auth, KV, test framework).

---

### Task 1: Project scaffold

**Files:**
- Create: `package.json`
- Create: `next.config.js`
- Create: `tsconfig.json`
- Create: `app/layout.tsx`
- Create: `app/globals.css`

**Interfaces:**
- Consumes: nothing (first task).
- Produces: a runnable Next.js App Router project. `app/layout.tsx` exports a default `RootLayout({ children })` that wraps children in `<html><body>`. `app/globals.css` defines page-level styling consumed by the layout and page.

- [ ] **Step 1: Create `package.json`**

```json
{
  "name": "edge-geolocation-greeting",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "^15.1.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "@vercel/functions": "^2.0.0"
  },
  "devDependencies": {
    "typescript": "^5.6.0",
    "@types/node": "^22.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0"
  }
}
```

- [ ] **Step 2: Create `next.config.js`**

```js
/** @type {import('next').NextConfig} */
const nextConfig = {};

module.exports = nextConfig;
```

- [ ] **Step 3: Create `tsconfig.json`**

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

- [ ] **Step 4: Create `app/globals.css`**

```css
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: radial-gradient(circle at 50% 0%, #1e293b, #0f172a);
  color: #e2e8f0;
  padding: 2rem;
}

.card {
  max-width: 32rem;
  width: 100%;
  background: rgba(30, 41, 59, 0.6);
  border: 1px solid rgba(148, 163, 184, 0.2);
  border-radius: 1rem;
  padding: 2.5rem;
  text-align: center;
  backdrop-filter: blur(8px);
}

.greeting { font-size: 2rem; font-weight: 700; line-height: 1.3; margin-bottom: 1.5rem; }
.flag { font-size: 3.5rem; display: block; margin-bottom: 0.5rem; }

.panel {
  text-align: left;
  background: rgba(15, 23, 42, 0.7);
  border-radius: 0.5rem;
  padding: 1rem 1.25rem;
  font-family: ui-monospace, "SFMono-Regular", Menlo, monospace;
  font-size: 0.85rem;
  margin: 1.5rem 0;
}
.panel-title { color: #94a3b8; font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 0.5rem; }
.panel-row { display: flex; justify-content: space-between; padding: 0.15rem 0; }
.panel-row span:first-child { color: #64748b; }
.panel-row span:last-child { color: #e2e8f0; }

.explainer { font-size: 0.8rem; color: #94a3b8; line-height: 1.5; }
```

- [ ] **Step 5: Create `app/layout.tsx`**

```tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: "Edge Geolocation Greeting",
  description: "A POC demonstrating Vercel edge architecture.",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

- [ ] **Step 6: Add a temporary placeholder page so the app boots**

Create `app/page.tsx` (replaced in Task 3):

```tsx
export default function Home() {
  return <main className="card"><p className="greeting">Scaffold OK</p></main>;
}
```

- [ ] **Step 7: Install and run**

Run:
```bash
npm install
npm run dev
```
Expected: dev server starts on `http://localhost:3000`; visiting it shows a card reading "Scaffold OK" on a dark background. Stop the server with Ctrl+C.

- [ ] **Step 8: Commit**

```bash
git config user.name "Claude" 2>/dev/null; git config user.email "noreply@anthropic.com" 2>/dev/null
git add -A
git commit -m "feat: scaffold Next.js App Router project"
```

---

### Task 2: Edge Middleware injects geolocation headers

**Files:**
- Create: `middleware.ts` (project root)

**Interfaces:**
- Consumes: nothing from prior tasks (uses `@vercel/functions` + `next/server`).
- Produces: on every matched request, sets these request headers, each a string (empty when data is unavailable, e.g. locally): `x-geo-country` (ISO-2, e.g. `EG`), `x-geo-city`, `x-geo-region`, `x-geo-latlng` (formatted `"<lat>,<lng>"`). Task 3 reads exactly these names.

- [ ] **Step 1: Create `middleware.ts`**

```ts
import { NextRequest, NextResponse } from "next/server";
import { geolocation } from "@vercel/functions";

// Run on all paths except Next.js internals and static assets.
export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
};

export function middleware(request: NextRequest) {
  const geo = geolocation(request);

  // Clone incoming headers and enrich with geo data.
  // Values are empty strings locally (no Vercel edge network).
  const headers = new Headers(request.headers);
  headers.set("x-geo-country", geo.country ?? "");
  headers.set("x-geo-city", geo.city ?? "");
  headers.set("x-geo-region", geo.countryRegion ?? "");
  headers.set(
    "x-geo-latlng",
    geo.latitude && geo.longitude ? `${geo.latitude},${geo.longitude}` : "",
  );

  return NextResponse.next({ request: { headers } });
}
```

- [ ] **Step 2: Verify it compiles and the app still runs**

Run:
```bash
npm run dev
```
Expected: dev server starts with no TypeScript or build errors, and `http://localhost:3000` still serves the "Scaffold OK" card (middleware runs but headers are empty locally — that's expected). Stop the server.

- [ ] **Step 3: Commit**

```bash
git add middleware.ts
git commit -m "feat: edge middleware injects geolocation headers"
```

---

### Task 3: Edge page renders the greeting

**Files:**
- Modify: `app/page.tsx` (replace the Task 1 placeholder entirely)

**Interfaces:**
- Consumes: request headers `x-geo-country`, `x-geo-city`, `x-geo-region`, `x-geo-latlng` set by Task 2; CSS classes (`card`, `greeting`, `flag`, `panel`, `panel-title`, `panel-row`, `explainer`) from Task 1's `globals.css`.
- Produces: the final rendered page (terminal deliverable).

- [ ] **Step 1: Replace `app/page.tsx` with the full implementation**

```tsx
import { headers } from "next/headers";

// Render this page on the Edge Runtime, fresh per request.
export const runtime = "edge";
export const dynamic = "force-dynamic";

// Convert an ISO-3166 alpha-2 code (e.g. "EG") into its flag emoji by
// offsetting each letter into the Unicode regional-indicator range.
function flagEmoji(country: string): string {
  const code = country.toUpperCase();
  if (!/^[A-Z]{2}$/.test(code)) return "🌐";
  return String.fromCodePoint(
    ...[...code].map((c) => 0x1f1e6 + c.charCodeAt(0) - 65),
  );
}

export default async function Home() {
  const h = await headers();
  const country = h.get("x-geo-country") ?? "";
  const city = h.get("x-geo-city") ?? "";
  const region = h.get("x-geo-region") ?? "";
  const latlng = h.get("x-geo-latlng") ?? "";

  const isLocal = !country && !city;
  const flag = flagEmoji(country);

  const locationLabel = isLocal
    ? "Localhost"
    : [city, region, country].filter(Boolean).join(", ");

  return (
    <main className="card">
      <span className="flag">{isLocal ? "🌐" : flag}</span>
      <p className="greeting">
        {isLocal
          ? "👋 Hello from Localhost"
          : `👋 Hello from ${locationLabel}`}
      </p>

      <div className="panel">
        <div className="panel-title">Raw edge data</div>
        <div className="panel-row"><span>country</span><span>{country || "—"}</span></div>
        <div className="panel-row"><span>city</span><span>{city || "—"}</span></div>
        <div className="panel-row"><span>region</span><span>{region || "—"}</span></div>
        <div className="panel-row"><span>lat,lng</span><span>{latlng || "—"}</span></div>
      </div>

      <p className="explainer">
        {isLocal
          ? "Geolocation is empty locally — deploy to Vercel to see real data. Edge Middleware reads your location at the nearest Vercel PoP and injects it as request headers; this page renders on the Edge Runtime."
          : "Edge Middleware detected your location at the nearest Vercel PoP and injected it as request headers. This page rendered on the Edge Runtime, physically close to you."}
      </p>
    </main>
  );
}
```

- [ ] **Step 2: Verify the localhost fallback renders**

Run:
```bash
npm run dev
```
Expected: `http://localhost:3000` shows a 🌐 globe, "👋 Hello from Localhost", a raw-data panel with all values as "—", and the local explainer text. No console errors.

- [ ] **Step 3: Sanity-check the flag helper (optional, throwaway)**

Run:
```bash
node -e "const f=c=>{const k=c.toUpperCase();return /^[A-Z]{2}$/.test(k)?String.fromCodePoint(...[...k].map(x=>0x1f1e6+x.charCodeAt(0)-65)):'🌐'};console.log(f('EG'),f('US'),f('XX'),f(''))"
```
Expected output: `🇪🇬 🇺🇸 🌐 🌐`

- [ ] **Step 4: Commit**

```bash
git add app/page.tsx
git commit -m "feat: edge page renders geolocation greeting"
```

---

### Task 4: Production deployment verification

**Files:** none (deployment + manual check).

**Interfaces:**
- Consumes: the complete app from Tasks 1–3.
- Produces: a live Vercel URL serving real geolocation.

- [ ] **Step 1: Verify a production build succeeds locally**

Run:
```bash
npm run build
```
Expected: build completes; output shows the page and `middleware` compiled with no errors. (The page may be listed as dynamic/edge.)

- [ ] **Step 2: Deploy to Vercel**

Either connect the Git repo at vercel.com (import project, accept defaults), or run:
```bash
npx vercel deploy
```
Expected: a deployment URL is printed.

- [ ] **Step 3: Verify real geolocation in production**

Open the deployment URL in a browser (and/or a phone on mobile data / a VPN in another country).
Expected: the greeting shows your real city/region/country with the correct flag emoji, and the raw-data panel is populated (not "—"). Switching region (VPN) changes the greeting.

- [ ] **Step 4: Commit any deploy config (if generated)**

```bash
git add -A
git commit -m "chore: vercel deployment config" || echo "nothing to commit"
```

---

## Self-Review

**Spec coverage:**
- Geolocation greeting at edge → Tasks 2 + 3. ✓
- Edge Middleware injecting `x-geo-*` headers → Task 2. ✓
- Edge Server Component reading headers, flag emoji, greeting, raw-data panel, explainer → Task 3. ✓
- Polished single page (styling) → Task 1 (`globals.css`) + Task 3 markup. ✓
- Local-dev fallback ("deploy to Vercel to see real geolocation") → Task 3 `isLocal` branch. ✓
- Unknown/missing country → globe 🌐 → `flagEmoji` regex guard + `isLocal`. ✓
- Manual verification only, no test framework → Tasks 1–4 verification steps. ✓
- Vercel deployment → Task 4. ✓

**Placeholder scan:** No TBD/TODO; all code blocks complete; the Task 1 placeholder page is explicitly replaced in Task 3. ✓

**Type consistency:** Header names `x-geo-country|city|region|latlng` identical in Task 2 (set) and Task 3 (get). `flagEmoji(country: string): string` defined and called consistently. CSS class names in Task 3 all exist in Task 1's `globals.css`. ✓
