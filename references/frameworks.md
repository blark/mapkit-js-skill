# Framework integrations

## Prefer official loader in app code

```bash
npm i @apple/mapkit-loader
```

```ts
import { load } from "@apple/mapkit-loader";

export async function createMap(el: HTMLElement, token: string) {
  const mapkit = await load({
    token,
    libraries: ["services", "full-map", "annotations"],
  });
  const map = new mapkit.Map(el, {
    center: new mapkit.Coordinate(37.3349, -122.009),
  });
  return { mapkit, map };
}
```

## React: mapkit-react

```bash
npm i mapkit-react
```

```tsx
import { Map, Marker } from "mapkit-react";

export function StoreMap({ token }: { token: string }) {
  // Give the wrapper or a parent explicit height via CSS
  return (
    <Map token={token}>
      <Marker latitude={46.52} longitude={6.57} />
    </Map>
  );
}
```

- Storybook / feature matrix: https://github.com/Nicolapps/mapkit-react
- Not every MapKit JS API is wrapped — fall back to imperative `mapkit` for gaps
- Keep token in env (`NEXT_PUBLIC_…` / `VITE_…`) for public MapKit JS tokens only
- **Version caveat:** current `mapkit-react` loads Apple’s **v5 full bundle** (`mk/5.x.x/mapkit.js`). Fine for simple markers/maps; for MapKit JS **6**, Look Around, modular libraries, or `mapkit.load`, use `@apple/mapkit-loader` + imperative Map instead

### Imperative React pattern (full API control)

```tsx
useEffect(() => {
  let map: mapkit.Map | undefined;
  let cancelled = false;

  (async () => {
    const mapkit = await load({ token, libraries: ["full-map", "annotations"] });
    if (cancelled || !ref.current) return;
    map = new mapkit.Map(ref.current, { /* … */ });
  })();

  return () => {
    cancelled = true;
    map?.destroy();
  };
}, [token]);
```

Strict Mode double-mount makes `destroy()` essential.

## Vue 3: @geoql/v-mapkit

```bash
npm i @geoql/v-mapkit
```

Community Vue components for MapKit JS (annotations, overlays, Look Around, search helpers):

- Package: `@geoql/v-mapkit`
- Repo: https://github.com/geoql/v-mapkit

Use when the project is already Vue 3 and wants declarative map components. For edge APIs, drop to the raw `mapkit` instance the library exposes.

## Next.js / SSR notes

1. Load MapKit only on the **client** (`"use client"`, dynamic import with `ssr: false`, or `useEffect`)
2. Do not import `mapkit` at module top-level on the server
3. Optional: emit Apple’s script tag from the server so the CDN fetch starts early (`@apple/mapkit-loader` SSR helpers)
4. Token route handlers for JWT minting stay server-only

## Angular

Community wrappers exist (e.g. ngx-apple-mapkit). Prefer thin wrappers around `@apple/mapkit-loader` if maintenance of a wrapper is unclear.

## Choosing a wrapper

| Situation | Choice |
|-----------|--------|
| Need full MapKit JS 6 surface | `@apple/mapkit-loader` + imperative API |
| Simple React markers/map (v5 bundle OK) | `mapkit-react` |
| Vue design-system app | `@geoql/v-mapkit` |
| Look Around / modular libs | Loader or modular CDN — not mapkit-react’s v5 full bundle |
| Static marketing page | CDN + `data-token` |
