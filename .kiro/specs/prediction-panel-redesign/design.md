# Design Document: Prediction Panel Redesign

## Overview

This design rebuilds `PredictionPanel` from a single-segment micro-estimate into three
stacked, rider-oriented blocks and adds a destination selector plus the Dashboard state to
drive it. The work is **frontend-only by default**; all data comes from existing endpoints
(`/api/departures`, `/api/timeline`, `/api/predict`). A new pure helper module
(`frontend/src/lib/predictionText.ts`) centralizes plain-language formatting so the panel
stays presentational and the logic stays unit-testable.

The three blocks, top to bottom:

1. **Next ride** (R1, R3, R4) — leads with the next upcoming departure from `/api/departures`:
   time-until-departure plus live delay, with a data-source badge.
2. **Journey estimate** (R2, R5) — expected duration from the selected stop to a user-chosen
   downstream destination, computed from `/api/timeline` nodes.
3. **Reliability** (R3, R4, R5) — the weather/delay-adjusted `/api/predict` result reframed as a
   plain-language verdict with a data-source indicator, preserving all graceful states.

### Research / verified code facts

The following were confirmed by reading the working tree and are treated as fixed constraints
(sources are files in `frontend/src`):

- `api.ts` unwraps the envelope `{ data, data_status }` into `ApiResult<T> = { data, status }`.
  **Inside components the data-source object is `result.status`, not `result.data_status`.**
- `api.timeline(routeId, stopId)` takes **two arguments** in the current tree (no `tripId`).
  tripId threading is only proposed in `arrival-timeline-selection-update` and is not implemented;
  the journey estimate must use the 2-arg form.
- `colors.ts` → `delayColorClass(delayMin)`: `>0` red (`text-red-600`), `<0` yellow
  (`text-yellow-500`), `0` slate (`text-slate-500`).
- `DeparturesPanel.tsx` exports `formatClock(iso)`, `formatDelay(delayMin)`, and
  `isPast(departure, now)`; the next-upcoming rule is "first departure in backend order with
  `isPast(dep, now) === false`". `now` defaults to `Date.now()` and is injectable for tests.
- `DataStatusBadge.tsx` is the single source/stale → label/color mapping (realtime/green,
  mock/orange, unavailable/slate, with `(stale)`). It is a pure function of its `status` prop.
- `ArrivalTimeline.tsx` already consumes `api.timeline(routeId, stopId)` (2-arg).
- `RouteSelector.tsx` scopes stops to the active direction (start→end, deduped) and uses a
  direction-flip reconcile effect (`useEffect` on `[stops]` clearing a selection whose `stop_id`
  is gone). The destination selector mirrors this.
- `Dashboard.tsx` owns `selectedLine`, `selectedStop`, `selectedDeparture` and resets
  `selectedDeparture` in both `handleLineChange` and `handleStopChange`. `PredictionPanel` is
  rendered in the right-hand "Choose a route" section beside `DeparturesPanel`, with
  `ArrivalTimeline` below. `PredictionPanel` currently takes only `routeId`, `stopId`, optional
  `pollIntervalMs`.

## Architecture

```mermaid
flowchart TD
    Dashboard[Dashboard.tsx\nlifted state] -->|selectedLine, selectedStop| RouteSelector
    Dashboard -->|selectedDestination + setter| DestinationSelector[Destination Selector]
    Dashboard -->|routeId, stopId, selectedDestination| PredictionPanel

    subgraph PredictionPanel[PredictionPanel.tsx]
        NextRide[Next ride block]
        Journey[Journey estimate block]
        Reliability[Reliability block]
    end

    NextRide -->|api.departures| API[(Existing API)]
    Journey -->|api.timeline 2-arg| API
    Reliability -->|api.predict| API

    NextRide --> PT[predictionText.ts helpers]
    Journey --> PT
    Reliability --> PT
    NextRide --> Badge[DataStatusBadge]
    Reliability --> Badge
    NextRide --> Colors[delayColorClass]
```

Each block owns its own React Query call (same pattern as the current panel and
`DeparturesPanel`): `enabled` only when `routeId` and `stopId` are present, polled on an
interval overridable for tests. The journey block's query is additionally gated on a chosen
destination. No shared/global query client is introduced.

### Three-block composition

- The panel renders a prompt (R5.1) when no line/stop is selected and does not fetch.
- Otherwise it renders the three blocks in order: Next ride, Journey estimate, Reliability.
- Loading and error states are per-concern: the Reliability block owns the prediction
  loading/error/unavailable states (R5.2–R5.6); the Next ride block owns the departures
  loading/empty states; the Journey block owns the no-destination and not-on-trip states.

## Components and Interfaces

### predictionText.ts (new, pure, no React)

```typescript
/** Whole-minute formatting, e.g. "16 min". Rounds; never prints -0. */
export function formatMinutesRounded(min: number): string;

/** "due" if <= 0; "in 1 min"; "in N min"; "—" if target ISO is invalid. */
export function formatTimeUntil(targetIso: string, now: number): string;

/** <1 → "Running about on time"; >=1 → "Running ~N min behind"; <=-1 → "Running ~N min ahead". */
export function delayVerdict(delayMin: number): string;

/** <1 → "About as scheduled"; >=1 → "~N min slower than scheduled"; <=-1 → "~N min faster than scheduled". */
export function adjustmentVerdict(adjustmentMin: number): string;

/** <1 → "on time"; >=1 → "N min late"; <=-1 → "N min early". */
export function formatDelayShort(delayMin: number): string;
```

Contract notes:
- All functions are deterministic; the caller passes `now` (no internal clock).
- Thresholds use magnitude `< 1` minute for the "on time / as scheduled" band so sub-minute
  noise rounds away (R3.3).
- `formatTimeUntil` parses `targetIso` via `new Date(...)`; `NaN` time → `"—"` (R3.6); a
  computed time-until `<= 0` → `"due"` (R3.5).
- No function ever emits `-0`; rounding normalizes `-0` to `0` before formatting (R3.4).

### Destination selector

A control mirroring `RouteSelector`'s `StopSearchBar` scoping, listing only downstream stops:
`stops.slice(stops.findIndex(s => s.stop_id === originStopId) + 1)`. It is disabled until a line
and stop are selected. Selecting a destination calls the Dashboard setter; the component mirrors
`RouteSelector`'s reconcile effect so a destination whose `stop_id` disappears from the active
direction (direction flip) is cleared.

Open design choice (records intent, not a blocker): the destination selector may live inside
`RouteSelector` (next to the stop bar) or as a small control owned by `PredictionPanel`'s journey
block. The recommendation is to place it near the stop selector in the "Choose a route" section so
origin and destination read together; either placement satisfies R2.1 as long as the downstream
filter and reset discipline hold.

### PredictionPanel props (extended)

```typescript
export interface PredictionPanelProps {
  routeId: string | null;
  stopId: string | null;
  /** Downstream destination stop_id for the journey estimate; null when none. */
  selectedDestination: string | null;
  /** Optional: the departure the rider selected, if useful for aligning the trip. */
  selectedDeparture?: Departure | null;
  pollIntervalMs?: number;
}
```

### Dashboard state wiring

Add `selectedDestination` (a `Stop | null`, or its `stop_id`) with the same reset discipline as
`selectedDeparture`:
- `handleLineChange`: when `route_id` changes, also `setSelectedDestination(null)`.
- `handleStopChange`: also `setSelectedDestination(null)` (covers direction flips, which cascade
  through `handleStopChange`).

Pass `selectedDestination` (as a `stop_id`) into `PredictionPanel`.

### Reused components/helpers

| Concern | Reuse |
| --- | --- |
| Delay color | `delayColorClass` from `colors.ts` |
| Clock/delay/past | `formatClock`, `formatDelay`, `isPast` from `DeparturesPanel.tsx` |
| Data-source badge | `DataStatusBadge` (vocabulary + appearance) for R4 |
| Timeline fetch | `api.timeline(routeId, stopId)` (2-arg) |
| Prediction fetch | `api.predict(routeId, stopId)` |
| Departures fetch | `api.departures(routeId, stopId)` |

## Data Models

No new backend data models in the default (frontend-only) path. The frontend consumes existing
types from `frontend/src/lib/types.ts`:

- `Departure { trip_id, scheduled, delay_min, expected }` — Next ride block.
- `TimelineNode { stop_id, name, stop_sequence, expected_arrival, is_current }` — Journey estimate.
  Node ordering is guaranteed: `node[0]` is the current stop (`is_current: true`), then downstream
  by increasing `stop_sequence`.
- `Prediction { expected_travel_min, scheduled_travel_min, adjustment_min, weather_used, available }`
  — Reliability block.
- `DataStatus { source, fetched_at, stale }` — exposed as `.status` on every `ApiResult<T>`.

Derived (frontend-only) values:
- **Upcoming_Departure**: first departure with `isPast(dep, now) === false`.
- **Journey duration (ms)**: `new Date(dest.expected_arrival) - new Date(origin.expected_arrival)`,
  where `origin` = the node with `is_current` true (or whose `stop_id` equals the selected stop) and
  `dest` = the node whose `stop_id` equals the selected destination. Converted to minutes and
  formatted by `formatMinutesRounded`.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a
system — essentially, a formal statement about what the system should do. Properties serve as the
bridge between human-readable specifications and machine-verifiable correctness guarantees.*

The testable surface here is the pure `predictionText.ts` module and the pure journey-duration /
downstream-filter logic. React rendering and badge appearance are covered by example/unit tests
(see Testing Strategy), not property tests.

### Property 1: Sub-minute delay reads as on time

*For any* delay value with magnitude strictly less than one minute, `formatDelayShort` returns
"on time" and `delayVerdict` returns "Running about on time".

**Validates: Requirements 3.1, 3.3**

### Property 2: Delay verdict direction and rounding

*For any* delay value with magnitude of one minute or more, `delayVerdict` reports "behind" when the
value is positive and "ahead" when the value is negative, using the whole-minute magnitude.

**Validates: Requirements 3.1**

### Property 3: Adjustment verdict direction and band

*For any* adjustment value, `adjustmentVerdict` returns "About as scheduled" when the magnitude is
under one minute, "~N min slower than scheduled" when positive and at least one minute, and
"~N min faster than scheduled" when negative and at least one minute.

**Validates: Requirements 3.2**

### Property 4: No negative zero in formatted output

*For any* numeric input to `formatMinutesRounded`, `formatDelayShort`, `delayVerdict`,
`adjustmentVerdict`, and `formatTimeUntil`, the returned string never contains a "-0" token.

**Validates: Requirements 3.4**

### Property 5: Time-until past or present reads "due"; invalid reads dash

*For any* target timestamp whose parsed time is less than or equal to `now`, `formatTimeUntil`
returns "due"; *for any* invalid ISO string, `formatTimeUntil` returns "—".

**Validates: Requirements 3.5, 3.6**

### Property 6: Downstream filter excludes origin and earlier stops

*For any* ordered active-direction stop list and any origin stop present in it, the destination
options equal exactly the stops after the origin's index, so the result never includes the origin or
any stop before it.

**Validates: Requirements 2.1**

### Property 7: Journey duration equals node arrival difference

*For any* timeline whose origin and destination nodes have valid arrival times, the computed journey
duration equals the destination arrival minus the origin arrival, expressed in whole minutes by
`formatMinutesRounded`.

**Validates: Requirements 2.2, 2.3**

## Error Handling

- **No line/stop selected (R5.1):** panel shows the select-a-line-and-stop prompt; no queries fire
  (`enabled` is false).
- **Loading (R5.2):** each block shows a loading state while its query is pending.
- **Prediction error (R5.3):** the Reliability block shows "Prediction is currently unavailable."
- **Prediction unavailable (R5.4):** when `available === false`, the Reliability block shows
  "Prediction unavailable."
- **Weather missing (R5.5, R5.6):** when `weather_used === false` but `available === true`, the
  Reliability block still shows the verdict and only notes the missing weather input; the prediction
  is never hidden solely because weather is missing.
- **No upcoming departure (R1.4):** the Next ride block shows a "no upcoming departures" state.
- **No destination chosen (R2.4):** the Journey block shows a prompt to pick a destination.
- **Destination not on this trip (R2.5):** when the chosen `stop_id` is absent from the timeline
  nodes, the Journey block shows a graceful "not on this trip" note.
- **Invalid timestamps:** `predictionText` functions treat unparseable ISO as `NaN` and return their
  placeholder ("—" for time-until) rather than numbers.
- **Data status null (R4.4):** the data-source indicator shows "Data unavailable" (slate).

## Testing Strategy

Vitest + jsdom per the existing conventions (`vite.config.ts`: `globals: true`,
`environment: "jsdom"`, `setupFiles: ["./src/test/setup.ts"]`). No shared QueryClient; per-component
tests build a local `new QueryClient({ defaultOptions: { queries: { retry: false } } })` via a
`renderWithClient` helper, mock endpoints with `vi.spyOn(api, "...").mockResolvedValue(result(x))`
(where `result<T>(data) => ({ data, status })` with a realtime, non-stale status), and call
`vi.restoreAllMocks()` in `afterEach`. Dashboard integration tests use module-level
`vi.mock("../lib/api", ...)` plus `vi.mock("react-leaflet", ...)` configured in `beforeEach`.

### Property-based tests (PBT applies to pure helpers)

The `predictionText.ts` helpers and the pure journey/filter logic are pure functions over large
input spaces, so property-based testing applies. Use a property-based testing library for
TypeScript (for example `fast-check`); do not hand-roll PBT. Configure a minimum of 100 iterations
per property. Tag each property test with a comment:
`Feature: prediction-panel-redesign, Property {number}: {property_text}`.

- Property 1–5: generated numeric delays/adjustments and generated/parametrized timestamps for the
  `predictionText` functions, including representative inputs 0, 0.2, 0.6, 1, 3, -2, large values,
  and invalid ISO strings.
- Property 6: generated ordered stop lists and a generated origin index for the downstream filter.
- Property 7: generated origin/destination arrival pairs for the journey-duration calculation.

### Example / unit tests

- Next ride block: picks the first non-past departure; renders time-until and delay with the
  correct color class; renders the data-source badge for realtime vs mock vs stale; shows the empty
  state when all departures are past.
- Journey block: shows the prompt when no destination; shows a duration when a valid destination is
  chosen; shows the not-on-this-trip note when the destination is absent from the nodes.
- Reliability block: renders the verdict when `available` is true; still renders with a
  weather-missing note when `weather_used` is false; shows the unavailable state when `available` is
  false; shows the error state when the query errors; shows loading while pending.
- Destination selector: downstream-only options; disabled until line+stop; cleared on
  stop change / direction flip.
- Dashboard integration: `selectedDestination` resets on line and stop change; props thread through
  to `PredictionPanel`.
- Data-source indicator reuses `DataStatusBadge` vocabulary (no new "live/estimated" wording — R4.6).

### Verification commands (from `frontend/`)

- `npm run build` (`tsc -b && vite build`)
- `npm run test` (`vitest run`)
- `npm run lint` (`eslint .`)

All three must be green. No commit is created (R6.4). The backend on port 8000 is left running and
untouched (R6.5). The `arrival-timeline-selection-update` working-tree changes are preserved (R6.6).

## R6 / Task 6 backend decision (recorded)

**Decision: NO backend change. Stay frontend-only; accept the documented tradeoff.**

Rationale: every block can be built from existing endpoints. The journey estimate is derived from
`/api/timeline` node arrival differences, which already reflect the schedule plus that trip's live
delay. The only gap is that this timeline-derived number is **not** end-to-end weather-model-adjusted
— only `/api/predict`'s single selected-stop→next-stop segment is weather-adjusted. Closing that gap
would require an additive backend change (a weather-adjusted multi-stop journey estimate), which is
out of scope for a frontend-focused redesign and adds backend risk for modest rider benefit.

Tradeoff accepted and documented: the journey number reflects schedule + trip live delay, not a
weather-adjusted end-to-end model.

Approval gate: IF a future iteration decides the weather-adjusted journey estimate is worth it, the
workflow MUST pause and request explicit user approval — restating the exact additive,
backward-compatible change (envelope degrades, does not fail; backend suite stays green with added
coverage) — before any backend code is written (R6.2, R6.3, R6.7). This design does not trigger that
gate.
