# Auth and loading

## Token types

Create tokens in Apple Developer → **Certificates, Identifiers & Profiles** → **Services** → **Maps** → **Tokens**.

| Token type | Use |
|------------|-----|
| **MapKit JS** | Interactive maps in the browser (this skill) |
| **Embed API** | Simple place embeds via URL (not full MapKit JS) |
| **Server API** | Apple Maps Server API (backend geocoding/search) |
| **Web Snapshots** | Static map images |

For interactive maps, use a **MapKit JS** token. Restrict by **domain** whenever possible (include `localhost` / preview hosts for development).

If the user only needs a **static image** → Web Snapshots. If they only need **server-side** geocode/search without a browser map → Server API. Do not force MapKit JS for those cases.

### Dashboard token (simple)

1. Create a MapKit JS token with domain restriction
2. Pass the token string to the browser via `data-token`, `@apple/mapkit-loader` `token`, or `authorizationCallback` → `done(token)`

Safe for the client when domain-restricted. Treat it like a public API key: still do not commit production secrets into public repos if policy forbids it; use env vars.

### Server-minted JWT (rotation / multi-tenant)

When you need short-lived tokens:

1. Create a Maps ID and MapKit JS private key (`.p8`) in the developer account (classic Maps setup)
2. On a **server only**, sign an ES256 JWT with Team ID, Key ID, and appropriate claims (issuer, issued-at, expiry, origin/domain as required by current Apple docs)
3. Expose `GET /api/mapkit-token` (or similar) that returns the JWT text
4. In the browser:

```js
mapkit.init({
  authorizationCallback(done) {
    fetch("/api/mapkit-token")
      .then((r) => r.text())
      .then(done)
      .catch((err) => console.error("MapKit token failed", err));
  },
  libraries: ["services", "full-map", "annotations"],
});
```

`authorizationCallback` may be invoked **more than once** during a session when tokens expire — implement it as a real fetch, not a one-shot constant, when using short-lived JWTs.

**Never** ship the `.p8` private key or Team-only secrets to the browser.

## Loading MapKit JS

### CDN (autoupdate major 6, modular)

Script URL: `https://cdn.apple-mapkit.com/mk/6.x.x/mapkit.core.js`

Required attributes for modular load:

| Attribute | Role |
|-----------|------|
| `crossorigin` + `async` | Recommended on every MapKit script tag |
| `data-callback` | Global function when libraries are ready |
| `data-token` | MapKit JS token (omit only if calling `mapkit.init` later) |
| `data-language` | BCP 47 language (`en-US`, `es-MX`, `zh-Hans`, …) |
| `data-libraries` | Comma-separated libraries (required with `mapkit.core.js`) |

Rules:

- Prefer **`mapkit.core.js`** + `data-libraries` in production
- Full bundle `…/mapkit.js` is a convenience demos-only load: it is **not** a complete surface — notably **`mapkit.LookAround` / `LookAroundPreview` and `mapkit.load` are not available** in the full bundle. Use modular core + libraries for those features
- Pin major with `6.x.x` (default). Use `5.x.x` only for legacy pins
- Pin tighter (`6.0.x` or exact version) for cache stability / regression control
- `data-callback` must name a **global** function present when load finishes

See `SKILL.md` for a complete HTML bootstrap example.

### `@apple/mapkit-loader` (bundlers)

```bash
npm i @apple/mapkit-loader
```

```js
import { load } from "@apple/mapkit-loader";

const mapkit = await load({
  token: tokenString,
  language: "en-US",
  libraries: ["services", "full-map", "annotations"],
});
```

Returns a typed `mapkit` object after script + libraries load. Prefer this in React/Vue/Svelte/Next client code. For SSR early-load helpers (`renderToHTMLString` / `renderHTMLAttributes`), see the package docs and `frameworks.md`.

## Libraries

Load only what you need via `data-libraries`, `mapkit.init({ libraries })`, or `mapkit.load(...)`.

| Library | Enables |
|---------|---------|
| `services` | Search, Geocoder, Directions, PlaceLookup, related types |
| `full-map` | Full `mapkit.Map` features |
| `map` | Basic `mapkit.Map` without overlays/annotations |
| `overlays` | Polyline/polygon/circle overlays |
| `annotations` | Marker/Image/custom annotations |
| `geojson` | `importGeoJSON` |
| `user-location` | User location display and controls |
| `look-around` | `mapkit.LookAround`, `mapkit.LookAroundPreview` |

**Typical interactive map + search:** `services,full-map,annotations`  
**Look Around:** add `look-around` (often with `services` if using PlaceLookup)

```js
mapkit.init({
  authorizationCallback: (done) => done(token),
  language: "en-US",
  libraries: ["services", "full-map", "annotations"],
});

// After core is present — promise API (MapKit JS 6):
await mapkit.load(["services", "annotations", "overlays"]);
// Look Around later:
await mapkit.load(["look-around"]);
```

`mapkit.load(libraryNames)` returns a **Promise**. Do not pass a ready callback as a second argument — it is ignored and never runs.

## Init events

```js
mapkit.addEventListener("configuration-change", (event) => {
  // status often "Initialized" when ready
});
mapkit.addEventListener("error", (event) => {
  console.error("MapKit error", event);
});
```

Use when debugging auth failures or coordinating multiple maps after a single init.

## Content Security Policy (optional)

MapKit JS supports nonce-based CSP. Allow Apple CDN for scripts/workers/images/connect and `blob:`:

```
script-src 'nonce-{nonce-value}' https://cdn.apple-mapkit.com;
style-src 'nonce-{nonce-value}';
img-src https://*.apple-mapkit.com blob:;
connect-src https://*.apple-mapkit.com blob:;
worker-src https://*.apple-mapkit.com blob:;
frame-src https://*.apple-mapkit.com;
```

Set the same `nonce` on the MapKit script element. Follow-on library scripts load from the MapKit CDN — include that host in `script-src` if not already allowed by the nonce on the first tag alone. Re-check Apple’s current CSP article if a strict CSP blocks map tiles or workers.

## Checklist

- MapKit JS token (not Embed-only) for interactive maps
- Domain allowlist includes every host that will call MapKit
- `authorizationCallback` can refresh short-lived JWTs
- Libraries required by features are loaded before constructing related APIs (include `look-around` for street imagery)
- Production uses modular `mapkit.core.js` + libraries when possible
- Default CDN major is **6** (`6.x.x`)
- No private keys in client bundles
