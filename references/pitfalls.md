# Pitfalls and debugging

## Blank map / gray box

1. **Container height is 0** — set explicit `height` / `min-height` (most common)
2. **Init before load** — constructing `Map` before `data-callback` / `load()` resolves
3. **Auth failure** — listen for `mapkit` `error` / check Network tab for 401/403 from Apple
4. **Wrong token type** — Embed or Server tokens are not substitutes for MapKit JS interactive maps
5. **Domain restriction** — token domains must include the current host (`localhost:3000` ≠ `127.0.0.1`)
6. **Ad blockers / privacy tools** — occasionally block Apple map CDNs; test in a clean profile

## Major version (5 vs 6)

- **Default in this skill:** CDN major **6** (`https://cdn.apple-mapkit.com/mk/6.x.x/…`)
- Major **5** (`5.x.x`) remains available for legacy pins
- Prefer modular `mapkit.core.js` + `data-libraries` on either major
- When upgrading 5 → 6, re-test auth, library list, and any code that depended on full-bundle globals; check [MapKit JS Release Notes](https://developer.apple.com/documentation/mapkitjs/mapkit-js-release-notes) for deprecations
- Align TypeScript types (`@types/apple-mapkit` major, or types from `@apple/mapkit-loader`) with the CDN major you load

## “Works in Safari, fails in Chrome” (or reverse)

Usually domain mismatch, third-party cookie/storage assumptions, or a browser extension. Confirm token restriction and console errors first.

## Confusing native MapKit with MapKit JS

| Native (Swift) | Web (this skill) |
|----------------|------------------|
| `import MapKit` | `mapkit` global / loader |
| `MKMapView` / SwiftUI `Map` | `mapkit.Map` |
| `CLLocationCoordinate2D` | `mapkit.Coordinate` |
| `LookAroundPreview` (SwiftUI) | `mapkit.LookAround` / `LookAroundPreview` (JS) |
| App entitlement + native key flow | Maps **web** token / JWT |

Do not paste SwiftUI snippets into a web project.

## Double initialization

Symptoms: warnings, broken gestures, leaked WebGL/resources.

- Guard SPA mounts with a ref flag
- Always `map.destroy()` on unmount
- Avoid calling `mapkit.init` repeatedly with conflicting options; init once per page lifetime when possible

## Token security mistakes

- Shipping `.p8` private keys in frontend bundles
- Committing unlimited, unrestricted tokens to public repos
- Using a single non-expiring JWT with no domain binding in production

Prefer domain-restricted MapKit JS tokens or short-lived server-minted JWTs.

## Search / geocode returns empty

- Region bias too tight or wrong hemisphere
- Filters exclude everything (`PointOfInterestFilter` / `AddressFilter`)
- Libraries for services not loaded
- Query too vague; try autocomplete then resolve
- Forgot to abort prior requests (`AbortController` / `options.signal`) and raced an older response over a newer one

## Overlays not visible

- Style stroke/fill opacity 0
- Coordinates ordered incorrectly / empty point array
- Overlay added before map ready
- Map region not showing the overlay’s bounds — call `showItems`

## Performance

- Too many unclustered annotations → set `clusteringIdentifier`
- Recreating the map on every React render → cache instance in ref
- Heavy GeoJSON on main thread → simplify geometry; load progressively

## Attribution / legal

Do not obscure the Apple Maps logo or Legal link. Custom CSS that covers map controls in the bottom corners often violates MapKit JS guidelines.

## TypeScript

```bash
npm i @apple/mapkit-loader
# community fallback (keep major aligned with CDN):
npm i -D @types/apple-mapkit
```

Prefer types shipped with `@apple/mapkit-loader` when available. Do not use the abandoned `mapkit-typescript` package.

## Quick debug snippet

```js
console.log({
  mapkit: typeof mapkit,
  version: mapkit?.version,
  build: mapkit?.build,
  libraries: mapkit?.loadedLibraries,
});
mapkit.addEventListener("error", (e) => console.error("mapkit error", e));
mapkit.addEventListener("configuration-change", (e) =>
  console.log("configuration-change", e)
);
```
