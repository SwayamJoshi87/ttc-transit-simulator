# TTC Transit Simulator

A web app for viewing and simulating TTC (Toronto Transit Commission) transit routes on an interactive map. Select any route to see its shape, stops, and live vehicle positions. The project is evolving toward a full **transit accessibility analysis platform** — letting users edit routes, save scenarios, and immediately see how changes affect how many people can reach destinations by transit.

---

## Screenshot

> _Screenshot placeholder — run `npm run dev` and visit http://localhost:3000_

---

## Features

- **Interactive route map** — all TTC Subway, Streetcar, and Bus routes rendered in WebGL via MapLibre GL JS
- **Click to inspect** — click any route to load its shape, canonical trips, and stop list
- **Multi-route display** — pin routes to keep them visible while browsing others; focused route drives the sidebar
- **Glow effect** — three stacked polyline layers (outer halo → inner halo → centerline) per route using `line-blur` paint expressions
- **Per-line route colors** — Line 1 yellow, Line 2 green, Line 4 purple; GTFS `route_color` for others; type-based fallback
- **Live vehicle positions** — buses and streetcars polled from TTC's official GTFS-RT feed every 15 seconds (subway excluded — TTC does not publish subway GPS)
- **Time-of-day simulation** — play/pause, scrub slider (04:00–28:00), speed multiplier, day-of-week selector
- **Animated vehicle sprites** — positions interpolated from real `stop_times` data across all active routes simultaneously
- **Direction selector** — switch between inbound/outbound trip headsigns per route
- **Stop list** — ordered stop names in the sidebar for the focused route
- **Light / Dark / System theme** — theme-aware map tiles (CartoDB Voyager / Dark Matter) and UI
- **Search** — filter routes by name or number in the sidebar
- **Feedback panel** — in-app feedback submission form

---

## Tech Stack

| Layer | Choice | Notes |
|---|---|---|
| Framework | Next.js 14 (App Router) | SSR, file-based routing, server components, 24h edge cache on GTFS API routes |
| Map | MapLibre GL JS + react-map-gl v8 | WebGL rendering, no API key required |
| Geocoding | Nominatim (OSM) | Free reverse/forward geocoding, Toronto bbox |
| Transit data | TTC GTFS static + GTFS-RT | Static: routes/stops/shapes/trips in Postgres; RT: live vehicle positions |
| Database | PostgreSQL (Aiven) + Drizzle ORM | Hosts GTFS tables; queried server-side via API routes |
| State | Zustand | `routeStore` (multi-route model) + `simulationStore` (playback) |
| UI | shadcn/ui + Tailwind CSS | Uses `@base-ui/react` (not Radix) — APIs differ |
| Language | TypeScript | Throughout |

---

## Architecture

### Component tree

```
app/layout.tsx
  └── ThemeProvider + GtfsProvider + TooltipProvider
        └── app/page.tsx
              ├── RouteSidebar              — route list, search, pin/focus controls, stop list
              ├── MapWrapper                — dynamic() SSR bypass (MapLibre is browser-only)
              │     └── TransitMap         — MapLibre Map, theme-aware style URL
              │           ├── RouteLayer (×N)        — glow polylines + stop circles per active route
              │           ├── LiveVehicles           — real-time bus/streetcar positions (GTFS-RT)
              │           └── SimulationSprites      — animated sprites from stop_times interpolation
              └── TimeControls              — bottom overlay: play/pause, slider, speed, day, sprites toggle
```

### Key source files

```
src/
  app/
    page.tsx                    # Root layout: SidebarProvider > RouteSidebar + Map + TimeControls
    layout.tsx                  # ThemeProvider + GtfsProvider + TooltipProvider
    api/
      gtfs/
        routes/route.ts         # GET /api/gtfs/routes — full route list (24h edge cache)
        routes/[routeId]/route.ts  # GET /api/gtfs/routes/:id — trips, stops, shapes (24h cache)
        vehicles/route.ts       # GET /api/gtfs/vehicles — live positions via GTFS-RT (15s cache)
      feedback/route.ts         # POST /api/feedback
  components/
    map/
      TransitMap.tsx            # MapLibre Map + all layers + theme tile swapping
      MapWrapper.tsx            # dynamic() wrapper to prevent SSR
      RouteLayer.tsx            # Per-route: 3 stacked line layers (glow) + stop circle layer
      SimulationSprites.tsx     # LiveVehicles (GTFS-RT) + SimulationSprites (stop_times)
      TimeControls.tsx          # Playback overlay
    sidebar/
      RouteSidebar.tsx          # Routes grouped Subway/Streetcar/Bus, search, pin, footer
    theme-provider.tsx          # next-themes wrapper (class strategy)
    theme-toggle.tsx            # Light/Dark/System dropdown
  store/
    routeStore.ts               # activeRoutes Map, focusedRouteId, pinnedRouteIds, routeCache
    simulationStore.ts          # currentTimeSec, isPlaying, speed, serviceDay, showSprites
  lib/
    routeColors.ts              # getRouteColor() — per-line subway overrides, GTFS color, type fallback
    simulation.ts               # getActiveTripsForRoute(), getSpritePosition() — pure functions
    gtfs/
      parser.ts                 # loadGTFS(), getStopsForTrip(), getCanonicalTrips(), parseGtfsTime()
      GtfsProvider.tsx          # React context — loads GTFS once, exposes via useGtfs()
      db.ts                     # Drizzle client — lazy pg Pool
      schema.ts                 # Drizzle table definitions + indices
      connection.ts             # Parses DATABASE_URL, strips sslmode for pg driver
    geocoding.ts                # reverseGeocode(), forwardGeocode() via Nominatim
```

### Data flow

**Route list** — fetched once on mount from `/api/gtfs/routes`, cached at the edge for 24 hours. Powers the sidebar list.

**Per-route data** — fetched on first click from `/api/gtfs/routes/[routeId]`. Returns canonical trips, stops, and shapes in one response (stops and shapes fetched in parallel via `Promise.all`). Edge-cached 24 hours; also cached in Zustand so the API is only hit once per route per session.

**Live vehicles** — `/api/gtfs/vehicles` proxies TTC's GTFS-RT feed. The feed URL is discovered from the Toronto Open Data CKAN API on first request and cached for the process lifetime. Polled every 15 seconds.

**GTFS context** — `GtfsProvider` loads the full static GTFS dataset once (stop_times, shapes, calendar, trips) into React context. Components call `useGtfs()` instead of re-fetching. The parsed Maps are too large for Zustand reactivity.

### State stores

| Store | Contents |
|---|---|
| `routeStore` | `activeRoutes: Map<routeId, ActiveRouteState>`, `focusedRouteId`, `pinnedRouteIds`, `routeCache` |
| `simulationStore` | `currentTimeSec`, `isPlaying`, `speed`, `serviceDay`, `showSprites` |

**Focus vs pin model**: clicking a route sets it as focused (replaces previous focus). Pinning keeps it in `activeRoutes` when focus moves elsewhere. The map renders every entry in `activeRoutes`; the sidebar panel acts only on the focused route.

### Map rendering

All map content renders via WebGL through MapLibre GL JS.

- **Glow effect** — three stacked `line` layers per route: outer halo (`line-blur` wide), inner halo, sharp centerline. Avoids slow SVG `filter: blur()`.
- **Stop circles** — `circle` layer on a GeoJSON source, not individual DOM markers.
- **Live vehicles** — all positions merged into a single GeoJSON `FeatureCollection` on one MapLibre source, filtered client-side to active routes.
- **Simulation sprites** — positions recomputed on `requestAnimationFrame` and pushed as a GeoJSON source update; MapLibre handles GPU rendering.
- **Theme tiles** — `mapStyle` prop swaps between CartoDB Voyager (light) and CartoDB Dark Matter (dark) URLs when the theme changes.

### Simulation

Time is stored as **seconds since midnight** in `simulationStore.currentTimeSec`. The slider spans 04:00–28:00 (TTC service-day convention; after-midnight trips exceed 24:00:00 in GTFS). When playing, `TimeControls` advances time on `requestAnimationFrame` by `Δt × speed`. `getSpritePosition()` linearly interpolates vehicle coordinates between consecutive stops.

### API routes

| Route | Purpose | Cache |
|---|---|---|
| `GET /api/gtfs/routes` | Full route list (id, name, type, color) | 24h edge |
| `GET /api/gtfs/routes/[routeId]` | Canonical trips, stops, shapes for one route | 24h edge |
| `GET /api/gtfs/vehicles` | Live vehicle positions from TTC GTFS-RT | 15s |
| `POST /api/feedback` | User feedback submission | — |

### Database

PostgreSQL (Aiven) via Drizzle ORM. Tables mirror the GTFS spec: `routes`, `trips`, `stops`, `stop_times`, `shapes`, `calendar`.

| Index | Purpose |
|---|---|
| `stop_times(trip_id)` | Fast stop lookup per trip |
| `trips(route_id)` | Fast trip lookup per route |
| `trips(route_id, is_canonical)` | Fast canonical trip filter |
| `shapes(shape_id)` | Fast shape point lookup |

**Canonical trips**: GTFS routes contain many variants (express, short-turn, late-night). The canonical trip per `(direction_id, trip_headsign)` is the one with the most stops. `npm run db:mark-canonical` pre-computes `is_canonical = true` and `stop_count` on the `trips` table once; the route API filters `WHERE is_canonical = true` at query time with no runtime `COUNT`.

---

## Setup

### Prerequisites

- Node.js 18+
- A PostgreSQL database (see [GTFS Data Setup](#gtfs-data-setup))

### 1. Clone and install

```bash
git clone <repo-url>
cd ttc-transit-simulator
npm install
```

### 2. Configure environment

Create `.env.local` in the project root:

```env
DATABASE_URL=postgresql://user:password@host:5432/dbname?sslmode=require
```

### 3. Apply database migrations

```bash
npx drizzle-kit generate
npx drizzle-kit migrate
```

> **Note**: `drizzle-kit migrate` may hang when creating indices on large tables (e.g. `stop_times` with ~800k rows) over a remote connection. If it hangs, run the `CREATE INDEX` statements directly — see `CLAUDE.md` for the Node.js one-liner.

### 4. Seed GTFS data

1. Download the TTC GTFS zip from the [TTC Open Data portal](https://open.toronto.ca/dataset/ttc-routes-and-schedules/) and extract it into the project root.
2. Run the seed scripts:

```bash
npm run db:seed            # imports routes, trips, stops, stop_times, shapes, calendar
npm run db:mark-canonical  # pre-computes is_canonical + stop_count (run once after every re-seed)
```

### 5. Run

```bash
npm run dev     # development server at http://localhost:3000
npm run build   # production build
npm run lint    # ESLint
```

---

## Roadmap

### Done
- Interactive map with all TTC routes (Subway, Streetcar, Bus)
- Multi-route display: focus + pin model
- Direction selector, stop list
- Glow effect (3-layer stacked polylines)
- Per-line route colors
- Dark / Light / System theme with theme-aware map tiles
- Time-of-day simulation: play/pause, slider, speed, day-of-week
- Animated vehicle sprites from `stop_times` interpolation
- MapLibre GL JS (WebGL) rendering — replaced react-leaflet
- PostgreSQL + Drizzle ORM backend — replaced flat-file GTFS reads
- Per-route API with parallel stops + shapes fetching
- DB indices for fast route loads
- Live vehicle positions from TTC GTFS-RT (buses + streetcars, 15s poll)
- GTFS-RT feed URL discovered from Toronto Open Data CKAN API
- Canonical trip pre-computation (`is_canonical` + `stop_count`)
- 24h edge cache on route list and per-route API

### To Do
- Edit mode: drag stops to new positions
- Edit mode: add/remove stops with reverse geocoding
- Named scenarios: save route edits and compare
- R5/r5py accessibility analysis sidecar service
- Isochrone and travel-time matrix visualization (MapLibre `fill` layers)
- Block-level accessibility choropleth (dissemination blocks)
- Export edited route as GTFS or GeoJSON

---

## Contributing

Issues and PRs welcome. See `CLAUDE.md` for architectural decisions, GTFS data notes, and implementation constraints.
