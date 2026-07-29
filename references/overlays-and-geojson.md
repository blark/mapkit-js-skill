# Overlays and GeoJSON

## Style

```js
const style = new mapkit.Style({
  strokeColor: "#0071e3",
  strokeOpacity: 0.9,
  lineWidth: 3,
  lineCap: "round",
  lineJoin: "round",
  // lineDash: [2, 4],
  fillColor: "#0071e3",
  fillOpacity: 0.15,
  // lineGradient: optional mapkit.LineGradient for polylines
});
```

## Overlay types

```js
// Polyline: array of Coordinates
const line = new mapkit.PolylineOverlay(pointsArray, { style });

// Polygon: array of Coordinates, or array of rings (outer ring + holes)
const poly = new mapkit.PolygonOverlay(pointsArray, { style });
const polyWithHole = new mapkit.PolygonOverlay([outerRing, holeRing], { style });

// Circle: center + radius in meters
const circle = new mapkit.CircleOverlay(centerCoord, radiusMeters, { style });

map.addOverlays([line, poly, circle]);
```

`pointsArray` / rings are `mapkit.Coordinate` values.

### Options

```js
{
  style,
  visible: true,
  enabled: true, // receives events when true
  selected: false,
  data: { id: "route-1" }, // app payload
}
```

### Interactivity

```js
line.addEventListener("select", () => {});
map.addEventListener("select", (e) => {
  if (e.overlay) { /* … */ }
});
```

See Apple’s “Adding interactivity to overlays” for hit-testing details.

## Tile overlays

```js
const tiles = new mapkit.TileOverlay("https://example.com/tiles/{z}/{x}/{y}.png", {
  minimumZ: 2,
  maximumZ: 16,
  opacity: 0.8,
});
map.addTileOverlay(tiles);
// tiles.reload() after template/data changes
```

Use only when licensed to overlay third-party tiles on Apple basemaps; keep Apple attribution visible.

## GeoJSON

Requires the `geojson` library (or full bundle).

```js
mapkit.importGeoJSON(geoJsonObjectOrUrl, {
  itemForPoint(pointCoord, geoJSON) {
    return new mapkit.MarkerAnnotation(pointCoord, {
      title: geoJSON.properties?.name,
    });
  },
  styleForOverlay(overlay, geoJSON) {
    overlay.style = style;
  },
  geoJSONDidComplete(result, geoJSON) {
    map.showItems(result);
  },
  geoJSONDidError(error, geoJSON) {
    console.error(error);
  },
});
```

Prefer a delegate when property-driven styling or custom point → annotation mapping is needed.

## Directions polylines

`Directions` route objects already provide `polyline` overlays — add those directly rather than rebuilding coordinates unless customizing style:

```js
route.polyline.style = style;
map.addOverlay(route.polyline);
```
