# Search, places, directions, Look Around

**Libraries:** Search / Geocoder / Directions / PlaceLookup need **`services`**. Look Around needs **`look-around`** (plus `services` when resolving places first).

MapKit JS **6** service methods are **promise-based**. Prefer `await` / `.then` and cancel with **`AbortSignal`** (`options.signal`). Callback overloads and `service.cancel(promise)` still exist but are **deprecated** (useful only for major-5-pinned code).

## Search

```js
const search = new mapkit.Search({
  region: map.region,
  includePointsOfInterest: true,
  includeAddresses: true,
  language: "en-US",
});

// Typeahead: abort the previous in-flight request
let controller = null;

async function runSearch(query) {
  controller?.abort();
  controller = new AbortController();
  try {
    const data = await search.search(query, { signal: controller.signal });
    // data.query, data.places, data.boundingRegion (CoordinateRegion when present)
    for (const place of data.places) {
      map.addAnnotation(new mapkit.PlaceAnnotation(place));
    }
    if (data.boundingRegion) {
      map.setRegionAnimated(data.boundingRegion);
    }
  } catch (err) {
    if (err?.name === "AbortError") return;
    console.error(err);
  }
}
```

`SearchResponse.boundingRegion` is already a `mapkit.CoordinateRegion` when present (absent when there are no results). Do not call `toCoordinateRegion()` on it.

### Autocomplete

```js
const acController = new AbortController();
try {
  const data = await search.autocomplete("appl", { signal: acController.signal });
  // data.results: displayLines, coordinate, …
} catch (err) {
  if (err?.name !== "AbortError") console.error(err);
}
// acController.abort() when the user types again
```

### Filters

```js
const poiFilter = mapkit.PointOfInterestFilter.including([
  mapkit.PointOfInterestCategory.Cafe,
  mapkit.PointOfInterestCategory.Restaurant,
]);

const addressFilter = mapkit.AddressFilter.including([
  mapkit.AddressCategory.Locality,
]);

const coffeeSearch = new mapkit.Search({
  region,
  regionPriority: mapkit.RegionPriority.Required,
  pointOfInterestFilter: poiFilter,
  addressFilter,
});
```

### Cancellation (v6)

Pass `signal` from an `AbortController` in the method options. Abort when the query changes or the component unmounts.

**Legacy (v5 / deprecated):** callback overloads; `search.cancel(returnedPromise)` cancels by promise (not a numeric id). Prefer `AbortSignal` on major 6.

## Geocoder

```js
const geocoder = new mapkit.Geocoder({ language: "en-US" });

const data = await geocoder.lookup("1 Apple Park Way, Cupertino");
const place = data.results[0];
map.setCenterAnimated(place.coordinate);

const rev = await geocoder.reverseLookup(coord);
console.log(rev.results[0]?.formattedAddress);

// With abort:
// await geocoder.lookup(query, { signal: controller.signal });
```

## Places (IDs, detail UI)

### PlaceLookup

```js
const lookup = new mapkit.PlaceLookup();
const place = await lookup.getPlace("I63802885C8189B2B");
// optional: await lookup.getPlace(id, { signal: controller.signal });
const map = new mapkit.Map("map", {
  region: new mapkit.CoordinateRegion(
    place.coordinate,
    new mapkit.CoordinateSpan(0.01, 0.01)
  ),
});
map.addAnnotation(new mapkit.PlaceAnnotation(place));
```

### PlaceDetail (non-map place card)

```js
const detail = new mapkit.PlaceDetail(element, place, {
  colorScheme: mapkit.ColorScheme.Adaptive,
  displaysMap: true,
});
// detail.destroy() when removing from DOM
```

`Place` objects expose coordinate, name, formattedAddress, pointOfInterestCategory, region, id, and related address fields — prefer PlaceAnnotation when the place is already resolved.

## Directions and ETA

```js
const directions = new mapkit.Directions();

const routeData = await directions.route({
  origin: "San Francisco, CA",
  destination: new mapkit.Coordinate(37.3349, -122.009),
  transportType: mapkit.TransportType.Automobile, // Walking | Cycling
  requestsAlternateRoutes: true,
  avoidTolls: false,
  // signal: controller.signal,
});
for (const route of routeData.routes) {
  // route.polyline is an overlay; route.steps, distance, expectedTravelTime
  map.addOverlay(route.polyline);
}

const etaData = await directions.eta({
  origin: startCoord,
  destinations: [endCoord],
  transportType: mapkit.TransportType.Automobile,
});
// etaData.etas[i].expectedTravelTime, distance, …
```

## Points of interest search

```js
const poi = new mapkit.PointsOfInterestSearch({
  center: map.center,
  radius: 1000,
  pointOfInterestFilter: poiFilter,
});
const data = await poi.search({ /* options, signal */ });
data.places.forEach((p) => map.addAnnotation(new mapkit.PlaceAnnotation(p)));
```

## Look Around (street-level imagery)

Requires the **`look-around`** library (modular load). **Not available in the full `mapkit.js` bundle** — use `mapkit.core.js` + `data-libraries="look-around,services"` (or load those libraries via the loader / `mapkit.load`).

Coverage is location-dependent.

```js
// data-libraries must include look-around (and services if using PlaceLookup)
const placeLookup = new mapkit.PlaceLookup();
const place = await placeLookup.getPlace("IBE1F65094A7A13B1");

// Interactive Look Around
const lookAround = new mapkit.LookAround(
  document.getElementById("look-around"),
  place
);

// Static preview at that place:
// const preview = new mapkit.LookAroundPreview(
//   document.getElementById("look-around-preview"),
//   place
// );

// When removing from the DOM:
// lookAround.destroy();
```

- Containers need explicit dimensions, same as maps
- Call `lookAround.destroy()` (from `AbstractLookAround`) when removing the view
- Not every coordinate has coverage — handle missing imagery in the UI

## Patterns that work well

1. Bias search with the **current map region**
2. Clear previous result annotations before applying a new query
3. `map.showItems(annotations, { animate: true, padding })` after results load
4. Handle empty `places` arrays with user-visible UI, not only `console.log`
5. Abort prior requests on typeahead keystrokes via `AbortController`
