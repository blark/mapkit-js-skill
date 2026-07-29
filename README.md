# mapkit-js

Agent skill for **MapKit JS** — Apple’s JavaScript API for interactive maps on the web.

Not native iOS/macOS MapKit (Swift/SwiftUI). If you need that, use a native MapKit skill instead.

## What it covers

- Auth: Maps tokens, domain restriction, server-minted JWT (`.p8` stays on the server)
- Loading: modular CDN (`mapkit.core.js` + libraries) and `@apple/mapkit-loader`
- Map bootstrap, annotations, clustering, custom callouts
- Search, geocoding, directions/ETA (MapKit JS **6** promise + `AbortSignal` style)
- Places (`PlaceLookup`, `PlaceDetail`, selection accessories)
- Look Around (`look-around` library)
- Overlays & GeoJSON
- React / Vue notes (`mapkit-react` v5 caveat, `@geoql/v-mapkit`)
- Common pitfalls (blank map, wrong token type, domain mismatch)

Defaults to CDN major **6** (`mk/6.x.x/…`); major 5 remains documented as a legacy pin.

## Install

### Agent Skills CLI

```bash
npx skills add blark/mapkit-js-skill -g -y
```

Or install from a local clone:

```bash
git clone https://github.com/blark/mapkit-js-skill.git
# symlink or copy into your agent skills directory, e.g.:
ln -s "$(pwd)/mapkit-js-skill" ~/.agents/skills/mapkit-js
```

### Manual

Copy or symlink this directory to:

| Agent | Path |
|-------|------|
| Universal (`skills` CLI) | `~/.agents/skills/mapkit-js` |
| Grok Build | `~/.grok/skills/mapkit-js` |
| Claude Code | `~/.claude/skills/mapkit-js` |

The directory must contain `SKILL.md` at its root (as in this repo).

## Layout

```
mapkit-js-skill/
├── SKILL.md                 # Workflow + triggers (entry point)
├── references/
│   ├── auth-and-loading.md
│   ├── map-and-annotations.md
│   ├── search-places-directions.md
│   ├── overlays-and-geojson.md
│   ├── frameworks.md
│   └── pitfalls.md
└── evals/
    └── evals.json           # Optional skill-creator-style eval prompts
```

Agents load `SKILL.md` when triggered, then open reference files as needed (progressive disclosure).

## When it triggers

Typical phrases: MapKit JS, Apple Maps on a website/SPA, `mapkit.init`, Maps tokens/JWT for the web, `MarkerAnnotation` / `PlaceAnnotation`, MapKit search or geocoding, directions/ETA in the browser, Look Around on the web, `mapkit-react`, `@geoql/v-mapkit`, `@apple/mapkit-loader`, migrating from Google Maps/Mapbox, or choosing between MapKit JS vs Maps Server API vs Web Snapshots.

It should **not** fire for SwiftUI/UIKit MapKit or Core Location native apps.

## Requirements

- An [Apple Developer](https://developer.apple.com) account and a **MapKit JS** Maps token (or server JWT minting setup)
- For production modular maps: load only the libraries you need (`services`, `full-map`, `annotations`, `look-around`, …)

Official docs: [MapKit JS](https://developer.apple.com/documentation/mapkitjs/)  
Loader: [`@apple/mapkit-loader`](https://github.com/apple/mapkit-loader)

## License

MIT
