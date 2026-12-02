# Implementation Plan — Departures/Timeline UI changes

Frontend root: `budapest-transit-monitor-2/frontend`. Project is React 18 + TypeScript, Vite, Tailwind CSS v4 (classes applied inline via `className`; `src/index.css` is just `@import "tailwindcss"`). Tests: Vitest + React Testing Library (`globals: true`, jsdom, jest-dom matchers auto-loaded via `src/test/setup.ts`, `@testing-library/user-event` available).

Commands (discovered, use these verbatim for verification):
- Build / type-check: `npm run build` (runs `tsc -b && vite build`) — run from `frontend/`.
- Tests: `npm run test` (runs `vitest run`) — run from `frontend/`. Target a file with `npm run test -- src/components/DeparturesPanel.test.tsx`.
- Lint: `npm run lint`.

## Confirmed facts from the code (do not re-derive)

- `Departure` (`src/lib/types.ts`): `{ trip_id: string; scheduled: string; delay_min: number; expected: string }`. `scheduled`/`expected` are ISO-8601 strings; `delay_min` is minutes, **positive = late, negative = early/rush**. `trip_id` is the stable React key.
- `TimelineNode` (`src/lib/types.ts`): `{ stop_id; name; stop_sequence; expected_arrival: string; is_current: boolean }`. **There is no delay field and no trip id on a TimelineNode.**
- `/api/departures` returns the whole active service day's departures (past AND future), already enveloped; `DeparturesPanel` reads `data.data`. `/api/timeline` is keyed only by `route_id` + `stop_id` and the backend anchors it on the *next real trip* serving that stop (`backend/prediction_service.py` `arrival_timeline`). The frontend `api.timeline(routeId, stopId)` has no trip parameter.
- Shared selection state lives in `Dashboard.tsx` (`selectedLine`/`selectedStop`), which passes `routeId`/`stopId` to `DeparturesPanel`, `PredictionPanel`, and `ArrivalTimeline`. There is **no** per-departure selection today.
- `DeparturesPanel.tsx` already has module-level helpers `formatClock`, `formatDelay`, and a private `delayTone` (returns `text-red-600` / `text-emerald-600` / `text-slate-500`). Rows are `<li>` inside `<ol className="divide-y divide-slate-100">`.
- `ArrivalTimeline.tsx` renders each node via `TimelineRow`; arrival time currently uses `text-slate-600`.
- `src/lib/colors.ts` defines only transit **mode** hex colors (`colorForMode`), **no** semantic delay colors. Semantic delay coloring today is the inline `delayTone` in DeparturesPanel.
- `LocalLinesList.tsx` is the project's canonical **selectable list** pattern to mirror: `<ul role="listbox">` of `<li role="option" aria-selected={...}>` each wrapping `<button type="button" onClick=...>`; scroll box `max-h-64 ... overflow-auto rounded-md border border-slate-200`; selected highlight `bg-slate-100 font-semibold`; controlled selection lifted to the parent via an `onSelect` callback (clicking the selected row again clears it with `null`).

## Design decisions (rationale, 1-2 sentences each)

- **Backend limitation / change 3 scope.** `/api/timeline` cannot be re-anchored on an arbitrary chosen trip without a backend change, and `TimelineNode` carries no trip id or delay. This is a frontend-only task, so the selected departure drives the timeline's *presentation*: its `expected`/`delay_min` label and color the timeline's current (head) node, and when nothing is selected the timeline keeps its existing next-trip behavior. The route+stop timeline fetch is unchanged. (Documented so the reviewer understands why the fetch is not re-keyed.)
- **"Past" basis = `expected`.** A departure is past when its realtime-adjusted `expected` time is before "now". `expected` (not `scheduled`) matches the app's realtime emphasis and the delay already baked into departures. "Now" is injected as a prop defaulting to `Date.now()` so tests are deterministic (mirrors the existing `pollIntervalMs` override convention).
- **Selection state in Dashboard, controlled panel.** Mirror `LocalLinesList`: lift `selectedDeparture` to `Dashboard`, pass `selectedDeparture` + `onSelectDeparture` into `DeparturesPanel`, and pass `selectedDeparture` into `ArrivalTimeline`. Clicking a row toggles selection; this keeps the pattern already used elsewhere in the app.
- **Delay color palette per request.** Late = red (`text-red-600`), rush/early = yellow (`text-yellow-500`), on-time = default. The user explicitly wants yellow for rush, which replaces the current emerald used by `delayTone`. Centralize this one semantic helper in `colors.ts` as a Tailwind-class function so DeparturesPanel and ArrivalTimeline share one source of truth.

## Items

- [ ] 1. Add a shared semantic delay-color helper to `src/lib/colors.ts`.
      Add `export function delayColorClass(delayMin: number): string` returning `text-red-600` when `delayMin > 0` (late), `text-yellow-500` when `delayMin < 0` (rush/early), and `text-slate-500` when `0`. This is the single source of truth for delay/rush coloring used by both panels (replaces DeparturesPanel's private emerald `delayTone`).
      Files: `src/lib/colors.ts`
      Verify: `npm run build` (from `frontend/`) type-checks clean; `npm run test -- src/lib` passes (colors has no test file today — build is the gate here).

- [ ] 2. Make `DeparturesPanel` a controlled selectable, scrollable list with grayed-out past departures.
      In `src/components/DeparturesPanel.tsx`: (a) extend `DeparturesPanelProps` with `selectedDeparture: Departure | null`, `onSelectDeparture: (d: Departure | null) => void`, and `now?: number` (default `Date.now()`). (b) Replace the private `delayTone` with `delayColorClass` from `../lib/colors`. (c) Add a module-level `export function isPast(departure: Departure, now: number): boolean` using `new Date(departure.expected).getTime() < now` (guard `NaN` → treat as not past). (d) Convert the list container to the scroll box: `<ol role="listbox" aria-label="Upcoming departures" className="max-h-56 divide-y divide-slate-100 overflow-y-auto rounded-md border border-slate-200">`. (e) Convert `DepartureRow` to a selectable `<li role="option" aria-selected={isSelected}>` wrapping a `<button type="button" onClick={() => onSelect(isSelected ? null : departure)}>`; it receives `isSelected`, `isPast`, and `onSelect`. Selected row adds `bg-slate-100 font-semibold`; past rows mute the clock to `text-slate-400` and force the delay text to `text-slate-400` (override the delay color so past rows read as inactive); future rows keep `delayColorClass`. Keep `key={departure.trip_id}`.
      Files: `src/components/DeparturesPanel.tsx`
      Verify: `npm run test -- src/components/DeparturesPanel.test.tsx` passes (after item 5); `npm run build` type-checks.

- [ ] 3. Thread `selectedDeparture` into `ArrivalTimeline` and color arrival times by delay/rush.
      In `src/components/ArrivalTimeline.tsx`: (a) extend `ArrivalTimelineProps` with `selectedDeparture?: Departure | null`. (b) Import `delayColorClass` from `../lib/colors`. (c) In `TimelineRow`, when the node `is_current` and a `selectedDeparture` is present, render the arrival time from `selectedDeparture.expected` (via `formatArrival`) instead of `node.expected_arrival`, and color that time with `delayColorClass(selectedDeparture.delay_min)` (late→red, rush→yellow, on-time→default `text-slate-600`); non-current nodes and the no-selection case keep `text-slate-600` and `node.expected_arrival`. Pass `selectedDeparture` down from the component to `TimelineRow`. Keep the existing route+stop timeline fetch untouched (see backend-limitation note above).
      Files: `src/components/ArrivalTimeline.tsx`
      Verify: `npm run test -- src/components/ArrivalTimeline.test.tsx` passes (after item 6); `npm run build` type-checks.

- [ ] 4. Lift `selectedDeparture` state into `Dashboard` and wire both panels.
      In `src/components/Dashboard.tsx`: (a) `import type { Departure } from "../lib/types"`. (b) Add `const [selectedDeparture, setSelectedDeparture] = useState<Departure | null>(null);`. (c) In `handleLineChange` and on stop change, reset `setSelectedDeparture(null)` when the route or stop changes so a stale trip never drives a different stop's timeline (change `onStopChange={setSelectedStop}` to a handler that also clears the selected departure). (d) Pass `selectedDeparture={selectedDeparture}` and `onSelectDeparture={setSelectedDeparture}` to `<DeparturesPanel>`, and `selectedDeparture={selectedDeparture}` to `<ArrivalTimeline>`.
      Files: `src/components/Dashboard.tsx`
      Verify: `npm run build` type-checks (no missing props); `npm run test -- src/components/Dashboard.test.tsx` passes (after item 7).

- [ ] 5. Update `DeparturesPanel.test.tsx` for selection, past-graying, and the yellow rush color.
      In `src/components/DeparturesPanel.test.tsx`: pass the new required props to every `<DeparturesPanel>` render (`selectedDeparture={null}`, `onSelectDeparture={() => {}}`, and a fixed `now` where "past" matters). Add tests: (a) **selection drives callback** — render with departures and an `onSelectDeparture` spy, `userEvent.click` a row's option, assert the spy is called with that `Departure`; clicking the already-selected row calls it with `null`. (b) **selected highlight** — render with `selectedDeparture` set to one item, assert that option has `aria-selected="true"`. (c) **past departures grayed** — with a fixed `now` after some `expected` times, assert past rows carry the muted class (query the row/option and assert `toHaveClass("text-slate-400")` on the muted element) and that a future row does not. (d) **rush is yellow** — a departure with negative `delay_min` renders its delay with class `text-yellow-500` (not emerald); a positive one is `text-red-600`. Keep the existing `formatDelay` unit tests unchanged.
      Files: `src/components/DeparturesPanel.test.tsx`
      Verify: `npm run test -- src/components/DeparturesPanel.test.tsx` — all tests pass.

- [ ] 6. Update `ArrivalTimeline.test.tsx` for selection-driven head time and delay/rush color.
      In `src/components/ArrivalTimeline.test.tsx`: existing renders stay valid (`selectedDeparture` is optional). Add tests: (a) **selection drives the current node's time** — render with a `selectedDeparture` whose `expected` differs from the current node's `expected_arrival`; assert the current (first) list item shows the selected departure's formatted time. (b) **late → red** — `selectedDeparture.delay_min > 0`; assert the current node's time element has class `text-red-600`. (c) **rush → yellow** — `selectedDeparture.delay_min < 0`; assert class `text-yellow-500`. (d) **no selection fallback** — without `selectedDeparture`, the current node shows `node.expected_arrival` and default color (unchanged behavior). Use the existing `renderWithClient` + `api.timeline` mock harness.
      Files: `src/components/ArrivalTimeline.test.tsx`
      Verify: `npm run test -- src/components/ArrivalTimeline.test.tsx` — all tests pass.

- [ ] 7. Update `Dashboard.test.tsx` for the end-to-end selection flow.
      In `src/components/Dashboard.test.tsx`: the existing `departuresFn`/`timelineFn` mocks already exist. Add a test that selects a line+stop (reusing existing selection helpers in that file), waits for departures to render, `userEvent.click`s a departure option, and asserts the arrival timeline's current node reflects the clicked departure's time/color. Also assert selecting a different stop clears the departure selection (timeline reverts to default). Keep existing layout/degraded-state tests unchanged.
      Files: `src/components/Dashboard.test.tsx`
      Verify: `npm run test -- src/components/Dashboard.test.tsx` — all tests pass.

- [ ] 8. Full verification.
      Run the whole suite and the production build to confirm nothing else regressed (RouteSelector, PredictionPanel, etc. are untouched but share the Dashboard tree).
      Files: none (verification only).
      Verify: from `frontend/`, `npm run test` passes with no failures, `npm run build` completes with no type errors, and `npm run lint` reports no new errors. Do NOT commit.

## Notes / assumptions

- `max-h-56` for the departures scroll box is a deliberate choice (shorter than LocalLinesList's `max-h-64`) to keep the compact "smaller box" the user asked for; adjust only if it clips a single row awkwardly.
- Rush color is `text-yellow-500` (readable yellow on white); `text-yellow-400` is too light for small text. On-time stays default slate.
- The selected-departure → timeline coupling colors/relabels the **current (head)** node only, because the backend timeline cannot be re-anchored per trip from the frontend. If the team later wants the *entire* selected trip's stop times, that requires a backend `/api/timeline` change (accept a `trip_id`) and is out of scope here.
- Do NOT commit (per task instructions). The implement/review loop's gate file remains `.agents/tasks/review.json` with `verdict == "APPROVED"`.
