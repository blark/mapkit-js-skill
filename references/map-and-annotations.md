# Map and annotations

## Geometry primitives

```js
const coord = new mapkit.Coordinate(latitude, longitude);
const span = new mapkit.CoordinateSpan(latDelta, lngDelta);
const region = new mapkit.CoordinateRegion(coord, span);
```

Prefer setting **`region`** (or `center` + camera distance APIs) over guessing pixel zoom levels from other map SDKs.

## Creating a map

```js
const map = new mapkit.Map("map", {
  region,
  mapType: mapkit.MapType.Standard, // MutedStandard | Satellite | Hybrid
  colorScheme: mapkit.ColorScheme.Adaptive, // Light | Dark
  showsCompass: mapkit.FeatureVisibility.Adaptive,
  showsZoomControl: true,
  showsMapTypeControl: false,
  isRotationEnabled: true,
  isScrollEnabled: true,
  isZoomEnabled: true,
  showsUserLocation: false,
  showsUserLocationControl: false,
  tracksUserLocation: false,
  padding: new mapkit.Padding(12, 12, 12, 12),
});
```

Constructor argument: element **id string** or `HTMLElement`. Load the `user-location` library when enabling user-location features.

### Useful Map methods

| Method | Purpose |
|--------|---------|
| `addAnnotation` / `addAnnotations` | Add pins |
| `removeAnnotation` / `removeAnnotations` | Remove pins |
| `addOverlay` / `addOverlays` | Shapes |
| `setCenterAnimated` / `setRegionAnimated` | Camera moves |
| `showItems(items, options)` | Fit annotations/overlays with padding |
| `destroy()` | Tear down (required in SPAs) |

### Camera helpers

```js
map.setCenterAnimated(coord);
map.setRegionAnimated(region);
map.cameraDistance = 2000; // meters from camera to center
map.setCameraDistanceAnimated(2000);
map.cameraBoundary = region; // or map rect / boundary description
map.cameraZoomRange = new mapkit.CameraZoomRange(500, 20000);
```

## Annotation types

| Class | When |
|-------|------|
| `MarkerAnnotation` | Default balloon pin |
| `ImageAnnotation` | Custom image URL(s) |
| `PlaceAnnotation` | Built from a `Place` / place id workflow |
| `Annotation` | Fully custom DOM via subclass / element factory |

### MarkerAnnotation

```js
const pin = new mapkit.MarkerAnnotation(coord, {
  title: "HQ",
  subtitle: "Main campus",
  color: "#0071e3",
  glyphText: "1", // short text glyph
  // glyphImage: { 1: "/pin.png", 2: "/pin@2x.png" },
  draggable: false,
  selected: false,
  calloutEnabled: true,
  clusteringIdentifier: "stores", // same id → clusters
  displayPriority: mapkit.AnnotationDisplayPriority.Required,
  data: { id: "store-1" },
});
map.addAnnotation(pin);
```

### Custom callouts (`AnnotationCalloutDelegate`)

Replace the whole callout element, or inject content into the standard bubble:

```js
const calloutDelegate = {
  // Full custom callout DOM:
  calloutElementForAnnotation(annotation) {
    const el = document.createElement("div");
    el.className = "review-callout";
    el.innerHTML = `<h1>${annotation.title}</h1>
      <a href="${annotation.data.reviewLink}">Review</a>`;
    el.style.width = "240px";
    return el;
  },
  // Or keep the system bubble chrome and only supply body content:
  // calloutContentForAnnotation(annotation) { return contentEl; },
  // Optional:
  // calloutLeftAccessoryForAnnotation / calloutRightAccessoryForAnnotation
  // calloutShouldAppearForAnnotation / calloutShouldAnimateForAnnotation
  // calloutAnchorOffsetForAnnotation / calloutAppearanceAnimationForAnnotation
};

const annotation = new mapkit.MarkerAnnotation(coord, {
  title: "Cafe",
  callout: calloutDelegate,
  data: { reviewLink: "https://example.com/review" },
});
```

### Clustering

1. Set the same `clusteringIdentifier` on members
2. Optionally set `map.annotationForCluster = (clusterAnnotation) => { ... return annotation }` to customize the cluster appearance

### Selection accessory (places UI)

```js
const accessory = new mapkit.PlaceSelectionAccessory({
  style: mapkit.PlaceSelectionAccessory.Styles.Callout, // CompactCallout | FullCallout | OpenInMaps | Automatic
});
annotation.selectionAccessory = accessory;
```

## User location

```js
map.showsUserLocation = true;
map.showsUserLocationControl = true;
map.tracksUserLocation = true; // re-center as the user moves

map.addEventListener("user-location-change", (event) => {
  // event.coordinate when available
});
```

Geolocation requires HTTPS (or localhost) and user permission. Handle denial gracefully: leave the control available, do not assume `userLocationAnnotation` exists.

## Events

Map and annotations use `addEventListener` / `removeEventListener`.

```js
map.addEventListener("select", (event) => {
  // event.annotation / event.overlay when relevant
});
map.addEventListener("deselect", () => {});
map.addEventListener("region-change-end", () => {
  const r = map.region;
});
map.addEventListener("single-tap", (event) => {});
map.addEventListener("double-tap", (event) => {});
map.addEventListener("long-press", (event) => {});
pin.addEventListener("select", () => {});
```

## DOM / layout requirements

```css
#map {
  width: 100%;
  height: 100%; /* or fixed px / dvh — zero height = blank map */
  min-height: 320px;
}
```

Parent flex layouts often need `min-height: 0` and an explicit height chain to the map node.

## Teardown

```js
map.destroy();
// null out stored map/annotation references so GC can run
```

Avoid constructing two maps on the same element without destroying the first.
