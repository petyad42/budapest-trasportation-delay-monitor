# Prediction Panel Redesign — Workflow Plan

> **How to use this file:** In a new session, paste the contents of this file (or
> reference its path) and say: *"Implement this plan as a workflow."* It is
> self-contained — an agent should not need to re-interview the user or
> rediscover the code facts below. All user decisions are already made.

---

## Project

- **Repo:** `/Users/macbook/Documents/BME/MSC_III/prompt_engi_hw/budapest-transit-monitor-2`
- **Stack:** React + TypeScript + Vite + Tailwind frontend; FastAPI backend.
- **Target component:** `frontend/src/components/PredictionPanel.tsx`

## Hard constraints (do not violate)

1. **Keep the website running.** A FastAPI backend runs with `--reload` on
   **port 8000**. Do **NOT** kill or restart it. Backend edits (if any)
   hot-reload automatically. Verify health with
   `curl -s -m 10 -o /dev/null -w "%{http_code}" http://127.0.0.1:8000/health`
   (expect `200`; a transient `000` during reload is fine — retry).
2. **Do NOT commit.** Leave all changes in the working tree for user review.
3. **Default to frontend-only.** Any backend change requires an explicit
   user-approval pause (see Task 6).
4. **Do not disturb the in-progress `arrival-timeline-selection-update` spec.**
   Its Task 1 tests may already be in the working tree. Work alongside them;
   do not revert them.

## User decisions (final)

- **1 = b:** Journey estimate goes to a **user-picked destination stop**.
- **2 = c:** Let the design phase decide the frontend/backend split by impact,
  but **default to frontend-only**; flag any backend change for approval first.
- **3 = a:** The panel **leads with the next ride + its live delay**.

---

## Problem statement

The Prediction panel shows a single-segment micro-estimate
(`"2.2 min / Scheduled 2 min / +0.2 min slower than scheduled"`) that is too
granular and abstract for a rider. Redesign it to:

- (a) lead with the next ride and its live delay,
- (b) offer a journey estimate to a user-chosen destination stop,
- (c) present reliability in plain language.

Data sources: GTFS schedule, realtime delays, weather — all via existing API.

## Requirements

- **R1 (lead with next ride):** Lead with the next departure for the selected
  line+stop — time-until plus live delay, e.g. `"Next in 4 min · 2 min late"`.
- **R2 (destination journey):** Let the user pick a destination stop downstream
  of the selected stop on the active direction, and show the expected journey
  duration current→destination.
- **R3 (plain language):** Reframe weather/delay info with a plain-language
  verdict (`"Running about on time"` / `"~3 min behind"`), rounding sub-minute
  noise to "on time".
- **R4 (trust indicator):** Show a live-vs-estimated indicator from the
  envelope's `data_status` (source/stale). **Reuse `DataStatusBadge`'s
  vocabulary** — realtime = "Real-time data" (green), mock = "Mock data"
  (orange), null = "Data unavailable" (slate), `stale` appends "(stale)". Do
  **not** invent new "live/estimated" wording.
- **R5 (graceful states):** Preserve all graceful states: no line/stop
  selected, loading, error, prediction unavailable, weather missing. Do not
  hide the prediction when `weather_used` is false; only hide when `available`
  is false.
- **R6 (backend policy):** Default to NO backend changes using existing
  endpoints. If design finds a modest additive backend change clearly worth it
  (e.g. a weather-adjusted journey estimate), it must be documented, kept
  backward-compatible / non-breaking (degrade-do-not-fail envelope), and
  **flagged for explicit user approval before implementation**. Keep the test
  suite green with added coverage.

---

## Verified code facts (do not re-discover — confirmed in working tree)

### Endpoints / data shapes

- **`Prediction`** (`backend/models.py`, `frontend/src/lib/types.ts`):
  `expected_travel_min`, `scheduled_travel_min`, `adjustment_min`
  (= expected − scheduled), `weather_used`, `available`.
  `/api/predict` computes a **single segment only** (selected stop → next
  stop). **There is NO destination parameter.**
- **`/api/timeline`** returns `TimelineNode[]`:
  `{ stop_id, name, stop_sequence, expected_arrival (ISO string), is_current }`.
  Ordering is guaranteed: `node[0]` is the current stop (`is_current: true`),
  then downstream stops by increasing `stop_sequence`.
  - **IMPORTANT:** In the current working tree, `api.timeline` takes **only
    `(routeId, stopId)` — 2 args, no `tripId`.** The `tripId` threading is only
    *proposed* in the `arrival-timeline-selection-update` spec and is **not yet
    implemented**. The journey estimate MUST use the 2-arg form.
  - **Journey estimate calc:** fetch timeline for the selected route+stop;
    origin = `node[0]` (or the node whose `stop_id` === selected stop);
    destination = node whose `stop_id` === chosen destination;
    duration = `new Date(dest.expected_arrival) − new Date(origin.expected_arrival)`.
- **`/api/departures`** → `Departure[]`:
  `{ trip_id, scheduled (ISO), delay_min, expected (ISO) }`.
- **`/api/lines/{route_id}/stops`** → `LineDirections`:
  `{ route_id, active_direction, directions: Direction[], stops: Stop[] }`.
  `stops` are the active direction's **ordered** stops (start→end, deduped).
  `Stop = { stop_id, name, lat, lon }`. `stop_id` is unique within a direction.
- **Envelope / `ApiResult`:** `api.*` returns `{ data, status }` where
  `status: DataStatus = { source: "realtime"|"mock", fetched_at, stale }`.
  For `/status` Dashboard reads `.status` (not `.data`).

### Existing helpers / components to reuse

- **`frontend/src/lib/colors.ts` → `delayColorClass(delayMin)`:**
  `>0` → `text-red-600` (late), `<0` → `text-yellow-500` (early), `0` →
  `text-slate-500`. Reuse for consistent delay coloring.
- **`DeparturesPanel.tsx`** helpers: `formatClock(iso)` (local HH:MM, 24h),
  `formatDelay(delayMin)`, `isPast(departure, now)` (compares the
  realtime-adjusted `expected` against `now`; `now` defaults to `Date.now()`
  and is injectable for tests). **Next-upcoming rule:** pick the *first*
  departure in backend order with `isPast(dep, now) === false`.
- **`DataStatusBadge.tsx`:** the only source/stale → label/color mapping.
  Reuse it (or its appearance) for R4.
- **`ArrivalTimeline.tsx`:** consumes `api.timeline(routeId, stopId)` (2-arg),
  `formatArrival(iso)` → local HH:MM.
- **`RouteSelector.tsx`:** fetches `LineDirections` via
  `api.stopsForLine(routeId, activeDirection)`. Downstream filter:
  `stops.slice(stops.findIndex(s => s.stop_id === originStopId) + 1)`.
  Note the direction-flip reconcile pattern (a `useEffect` on `[stops]` clears a
  selection whose `stop_id` is no longer present) — mirror it for the
  destination.

### Dashboard state wiring

`frontend/src/components/Dashboard.tsx` owns lifted state:
`selectedLine`, `selectedStop`, `selectedDeparture` (all `useState`).
Add `selectedDestination` with the same reset discipline:
- In `handleLineChange`: when `route_id` changes, also
  `setSelectedDestination(null)`.
- In `handleStopChange`: also `setSelectedDestination(null)` (this also covers
  direction flips, which cascade through `handleStopChange`).
`PredictionPanel` is rendered in the right-hand "Choose a route" section
alongside `DeparturesPanel`, with `ArrivalTimeline` below. `PredictionPanel`
currently takes only `routeId`, `stopId`, optional `pollIntervalMs` — extend
its props to receive `selectedDestination` (and `selectedDeparture` if useful).

### Test conventions (Vitest + jsdom)

- Config in `vite.config.ts`: `globals: true`, `environment: "jsdom"`,
  `setupFiles: ["./src/test/setup.ts"]` (jest-dom + cleanup; no shared
  QueryClient).
- **Per-component tests** (`PredictionPanel.test.tsx`, `DeparturesPanel.test.tsx`,
  `ArrivalTimeline.test.tsx`): local
  `new QueryClient({ defaultOptions: { queries: { retry: false } } })` via a
  `renderWithClient` helper; mock with
  `vi.spyOn(api, "predict").mockResolvedValue(result(x))` where
  `result<T>(data) => ({ data, status })` and
  `status = { source: "realtime", fetched_at: "2024-01-01T00:00:00Z", stale: false }`;
  `vi.restoreAllMocks()` in `afterEach`.
- **Dashboard integration tests** (`Dashboard.test.tsx`): module-level
  `vi.mock("../lib/api", ...)` with one `vi.fn()` per endpoint, plus
  `vi.mock("react-leaflet", ...)`; configure `mockResolvedValue` in
  `beforeEach`.
- Check `frontend/src/lib/colors.test.ts` for the exact `*.test.ts` import style.

### package.json scripts (run from `frontend/`)

- build: `npm run build` → `tsc -b && vite build`
- test (single run): `npm run test` → `vitest run`  (watch is `test:watch`)
- lint: `npm run lint` → `eslint .`
- quick type-check while iterating: `npx tsc -b`

---

## Proposed solution

Rebuild `PredictionPanel` into three stacked blocks:

1. **Next ride** — from `/api/departures`: the next upcoming departure
   (time-until + live delay via `delayColorClass` + a data-status badge). This
   is the lead (R1, R3, R4).
2. **Journey estimate** — to a user-chosen destination stop, computed from
   `/api/timeline` nodes (2-arg call): `destination.expected_arrival −
   origin.expected_arrival`. Handle no-destination-selected and
   destination-not-on-this-trip cases gracefully (R2, R5).
3. **Reliability verdict** — reframe `/api/predict` + weather into a
   plain-language verdict with the data-status indicator; preserve
   weather-missing and prediction-unavailable states (R3, R4, R5).

Add a destination stop selector scoped to downstream stops of the active
direction. The design phase explicitly records whether a small additive backend
change (weather-adjusted journey estimate) is worth it; if yes, PAUSE for user
approval before any backend code.

---

## Task breakdown (test-driven, incremental, each a demoable increment)

> Recommended workflow shape: a short design/decision step (Task 6 gate) can run
> first or be folded into the plan review, then an implement-and-review loop over
> Tasks 1–5 and 7. Reviewer is always the last step in any loop.

### Task 1 — Plain-language formatting + verdict helpers
Create `frontend/src/lib/predictionText.ts` (pure, no React) + `predictionText.test.ts`.
Helpers (pure, deterministic, caller passes `now`; treat invalid ISO as `NaN`;
never print `-0`):
- `formatMinutesRounded(min)` → whole minutes, e.g. "16 min".
- `formatTimeUntil(targetIso, now)` → "due" if ≤0, "in 1 min", "in N min", "—" if invalid.
- `delayVerdict(delayMin)` → `<1` "Running about on time"; `≥1` "Running ~N min behind"; `≤-1` "Running ~N min ahead".
- `adjustmentVerdict(adjustmentMin)` → `<1` "About as scheduled"; `≥1` "~N min slower than scheduled"; `≤-1` "~N min faster than scheduled".
- `formatDelayShort(delayMin)` → `<1` "on time"; `≥1` "N min late"; `≤-1` "N min early".
Unit-test representative inputs (0, 0.2, 0.6, 1, 3, -2, large, invalid ISO).
**Demo:** helper tests pass with human-readable strings. **Do not** touch
`PredictionPanel.tsx`/`Dashboard` in this task.

### Task 2 — Destination stop selector
Add a destination selector scoped to the active direction's ordered stops,
**excluding the selected stop and anything before it**
(`stops.slice(originIndex + 1)`). Wire `selectedDestination` into Dashboard
lifted state with reset-on-change (line route_id change, stop change, direction
flip). Unit-test the downstream filter and reset behavior.
**Demo:** picking line+stop enables a destination dropdown listing only
downstream stops; changing the stop resets the destination.

### Task 3 — "Next ride" block
From `/api/departures`, pick the next upcoming departure (first with
`!isPast(dep, now)`), render time-until (`formatTimeUntil`) + live delay
(`formatDelayShort` + `delayColorClass`) + a data-status badge from
`data_status`. Tests. **Demo:** panel leads with the next ride and its delay;
badge reflects realtime vs mock/stale.

### Task 4 — "Journey estimate" block
Compute current→destination duration from `/api/timeline` nodes (2-arg
`api.timeline(routeId, stopId)`). Origin = `node[0]`/`is_current` or match by
selected `stop_id`; destination = match by chosen `stop_id`; duration =
`dest.expected_arrival − origin.expected_arrival`, formatted with
`formatMinutesRounded`; show scheduled comparison where derivable. Handle
no-destination (prompt) and destination-not-on-this-trip (graceful note).
Tests incl. edge cases. **Demo:** selecting a destination shows e.g.
"~16 min to X"; no destination shows a prompt.

### Task 5 — "Reliability" block
Reframe `/api/predict` + weather into a plain-language verdict (Task 1 helpers)
with the data-status indicator. Preserve weather-missing note and
prediction-unavailable state (do not hide prediction when `weather_used` is
false; only hide when `available` is false). Tests across
available/weather-missing/unavailable. **Demo:** plain-language reliability line
+ data-source badge across states.

### Task 6 — Design-gated optional backend evaluation
The design must record an explicit decision on whether to add a weather-adjusted
journey estimate on the backend. **If the decision is to change the backend, the
workflow STOPS and asks the user for approval** (restating the exact additive,
backward-compatible change) before implementing. Otherwise this is a no-op and
the journey estimate stays timeline-derived (frontend-only).
**Demo:** design decision recorded; no backend code without approval.

### Task 7 — Wire up + verify
Compose the three blocks into the redesigned `PredictionPanel`; update
`PredictionPanel.test.tsx` and `Dashboard.test.tsx` for the new structure,
states, and destination flow; preserve all graceful states (R5). From
`frontend/` run `npm run build`, `npm run test`, `npm run lint` — all green; fix
regressions. Capture exact commands + results. No commit.
**Demo:** full redesigned panel renders across all states; build + tests + lint
green.

---

## Verification

From `/Users/macbook/Documents/BME/MSC_III/prompt_engi_hw/budapest-transit-monitor-2/frontend`:

```bash
npm run build   # tsc -b && vite build
npm run test    # vitest run
npm run lint    # eslint .
```

All must be green. If the optional backend change is **approved and
implemented**, also run the backend suite from the backend dir using the project
venv:

```bash
cd /Users/macbook/Documents/BME/MSC_III/prompt_engi_hw/budapest-transit-monitor-2
.venv/bin/pytest backend
```

Report exact commands and results. If something cannot run, say so explicitly
rather than claiming success. **Do not commit.** Keep the backend on port 8000
untouched.

---

## Known tradeoff to document (not a blocker)

A timeline-derived journey number reflects schedule + that trip's live delay but
is **NOT** end-to-end weather-model-adjusted; only `/api/predict`'s single
segment is weather-adjusted. The optional backend change (Task 6) would address
this. Default is to accept this tradeoff and stay frontend-only unless the user
approves the backend change.
