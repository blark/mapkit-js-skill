---
name: mapkit-js
description: >
  Embed interactive Apple Maps on the web with MapKit JS (not native iOS MapKit).
  Use when the user wants MapKit JS, Apple Maps on a website or SPA, mapkit.init,
  Maps tokens/JWT for MapKit JS, MarkerAnnotation/PlaceAnnotation, MapKit search
  or geocoding, directions/ETA in the browser, Look Around on the web, mapkit-react,
  v-mapkit / @geoql/v-mapkit, or @apple/mapkit-loader. Also use when migrating web maps
  from Google Maps/Mapbox to Apple Maps, or choosing between MapKit JS, the Maps Server
  API, and Web Snapshots. Do not use for SwiftUI/UIKit MapKit, Core Location, or native iOS maps.
---

# MapKit JS

Procedural guide for **MapKit JS** — Apple’s JavaScript maps API for web pages and web apps.

**Not this skill:** native iOS/macOS **MapKit** (Swift/SwiftUI). If the stack is UIKit/SwiftUI, stop and use a native MapKit skill instead.

**Adjacent products (not interactive MapKit JS):** **Web Snapshots** (static map images) and **Maps Server API** (backend geocode/search). If the user only needs those, route them accordingly — token types and differences are in `references/auth-and-loading.md`.

## Official sources

- Docs: https://developer.apple.com/documentation/mapkitjs/
- AI-readable Apple docs: replace `developer.apple.com` with `sosumi.ai` on any docs URL
- Full Markdown corpus (optional deep dive): https://github.com/zhangyu1818/apple-docs-for-rag/tree/main/MapKitJS
- Loader + types: `@apple/mapkit-loader` — https://github.com/apple/mapkit-loader

## Workflow

Follow these steps in order for any MapKit JS task.

### 1. Identify the surface

| Surface | Use |
|---------|-----|
| Vanilla HTML/JS | CDN script + `data-token` / `mapkit.init` |
| Modern bundler (Vite, Next, etc.) | Prefer `@apple/mapkit-loader` |
| React | `mapkit-react` *or* loader + imperative Map |
| Vue 3 | `@geoql/v-mapkit` *or* loader + imperative Map |

Completion: framework choice recorded; load path selected.

### 2. Auth first

MapKit JS will not render without a **Maps token** (MapKit JS type). Prefer domain-restricted tokens from Apple Developer → Certificates, Identifiers & Profiles → **Services** → **Maps** → **Tokens**.

Details: **`references/auth-and-loading.md`** (token types, JWT rotation, `data-token` vs `authorizationCallback`, libraries, CSP).

Completion: token strategy chosen (static dashboard token vs server-minted JWT); secrets never committed to the client repo as long-lived private keys.

### 3. Bootstrap mapkit, then construct the map

Order matters:

1. Load MapKit JS (CDN or `@apple/mapkit-loader`)
2. Authorize (`data-token`, `data-callback`, or `mapkit.init({ authorizationCallback })`)
3. Wait until libraries are ready (callback / resolved `load()` promise / init events)
4. `new mapkit.Map(elementOrId, options)`
5. On unmount in SPAs: call `map.destroy()` and drop references

Minimal CDN pattern (major **6**, modular core + libraries):

```html
<div id="map" style="width:100%;height:100dvh"></div>
<script
  crossorigin
  async
  src="https://cdn.apple-mapkit.com/mk/6.x.x/mapkit.core.js"
  data-callback="initMap"
  data-token="YOUR_MAPKIT_JS_TOKEN"
  data-libraries="services,full-map,annotations"
></script>
<script>
  window.initMap = function () {
    const center = new mapkit.Coordinate(37.3349, -122.0090);
    const span = new mapkit.CoordinateSpan(0.05, 0.05);
    const map = new mapkit.Map("map", {
      region: new mapkit.CoordinateRegion(center, span),
      showsUserLocationControl: true,
    });
    map.addAnnotation(
      new mapkit.MarkerAnnotation(center, {
        title: "Apple Park",
        color: "#0071e3",
      })
    );
  };
</script>
```

- Prefer `mapkit.core.js` + explicit `data-libraries` in production
- Full bundle `…/mapkit.js` is demos-only: it does **not** load everything (no Look Around, no `mapkit.load`) — use modular core + libraries for those
- Legacy pin: `5.x.x` still works if the project must stay on major 5

Bundler pattern:

```js
import { load } from "@apple/mapkit-loader";

const mapkit = await load({
  token: process.env.NEXT_PUBLIC_MAPKIT_TOKEN, // public MapKit JS token only
  language: "en-US",
  libraries: ["services", "full-map", "annotations"],
});

const map = new mapkit.Map(containerEl, { /* options */ });
// later: map.destroy();
```

Details: **`references/map-and-annotations.md`**.

Completion: map mounts without auth errors; region/center correct; teardown defined for SPAs.

### 4. Add features only after the map works

| Need | Primary API | Reference |
|------|-------------|-----------|
| Pins / custom callouts | `MarkerAnnotation`, `ImageAnnotation`, `AnnotationCalloutDelegate` | `map-and-annotations.md` |
| Place IDs / rich place UI | `PlaceLookup`, `PlaceAnnotation`, `PlaceDetail`, `PlaceSelectionAccessory` | `search-places-directions.md` |
| Text search / autocomplete | `mapkit.Search` | `search-places-directions.md` |
| Forward/reverse geocode | `mapkit.Geocoder` | `search-places-directions.md` |
| Routes / ETA | `mapkit.Directions` | `search-places-directions.md` |
| Look Around (street imagery) | `mapkit.LookAround`, `mapkit.LookAroundPreview` | `search-places-directions.md` |
| Shapes / GeoJSON | overlays + `mapkit.importGeoJSON` | `overlays-and-geojson.md` |
| React/Vue wrappers | mapkit-react, `@geoql/v-mapkit` | `frameworks.md` |

Completion: feature implemented with the matching library loaded; errors handled in search/directions callbacks.

### 5. Hardening checklist

Before calling the work done, verify:

- [ ] **Web only** — no SwiftUI `Map` / `MKMapView` mixed into a web solution
- [ ] **Token type** is MapKit JS (not Embed-only or Server API alone) for interactive maps
- [ ] **Domain restriction** matches the deployment host (localhost included during dev if required)
- [ ] **Container has height** — maps collapse to 0px without explicit CSS height
- [ ] **Init order** — Map constructed only after load/auth completes
- [ ] **SPA lifecycle** — `map.destroy()` on unmount; no double-init of the same container
- [ ] **Private keys** stay server-side if using JWT minting; only the MapKit JS token string reaches the browser
- [ ] **Attribution** — do not cover Apple logo / Legal links
- [ ] **Types** — use `@apple/mapkit-loader` or `@types/apple-mapkit` when TypeScript

Details when something fails: **`references/pitfalls.md`**.

Completion: checklist items that apply are satisfied or explicitly deferred with reason.

## Decision defaults

When the user does not specify:

1. **Loader:** `@apple/mapkit-loader` in app code; CDN script in static HTML demos
2. **Version:** major `6` autoupdate URL (`6.x.x`); keep `5.x.x` only when pinning for legacy compatibility
3. **Annotations:** `MarkerAnnotation` for simple pins; `PlaceAnnotation` when working from a Place
4. **React:** `mapkit-react` for declarative maps if they already use React and want components; otherwise loader + effects
5. **Auth:** domain-restricted dashboard MapKit JS token for prototypes; short-lived server JWT for production multi-domain or rotation needs

## Output shape

When writing code for the user:

1. Auth + load path first
2. Map construction with explicit region/center
3. Feature code (annotations, search, etc.)
4. Cleanup (`destroy`) when relevant
5. Env var names for tokens; never invent real token strings — use placeholders

## Further reading

| File | When to load |
|------|----------------|
| `references/auth-and-loading.md` | Tokens, JWT, CDN, libraries, init events |
| `references/map-and-annotations.md` | Map options, markers, callouts, clustering, events, user location |
| `references/search-places-directions.md` | Search, geocode, places, directions, ETA, Look Around |
| `references/overlays-and-geojson.md` | Polyline/polygon/circle, styles, GeoJSON |
| `references/frameworks.md` | React/Vue wrappers and SSR notes |
| `references/pitfalls.md` | Debugging blank maps, major versions, common mistakes |
