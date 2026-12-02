# Implementation Plan: Prediction Panel Redesign

## Overview

This plan rebuilds `PredictionPanel` into three rider-oriented blocks (Next ride, Journey
estimate, Reliability) and adds a destination selector plus the Dashboard state to drive it.
The work is frontend-only by default and reads from existing endpoints (`/api/departures`,
`/api/timeline` 2-arg, `/api/predict`). It starts with a pure, fully tested formatting module
(`frontend/src/lib/predictionText.ts`), then builds the destination selector and Dashboard
state, then each block, then composes everything into the redesigned panel and verifies via
`npm run build`, `npm run test`, and `npm run lint`. Each task builds on the prior ones and
ends by wiring the blocks together so no code is left orphaned.

## Tasks

- [x] 1. Plain-language formatting and verdict helpers (pure module)
  - [x] 1.1 Implement `frontend/src/lib/predictionText.ts`
    - Create a pure, React-free module exporting `formatMinutesRounded`, `formatTimeUntil`, `delayVerdict`, `adjustmentVerdict`, and `formatDelayShort` per the design's Components and Interfaces contract.
    - `formatMinutesRounded(min)`: whole-minute string (e.g. "16 min"); round; normalize `-0` to `0` so output never contains a "-0" token.
    - `formatTimeUntil(targetIso, now)`: parse via `new Date(targetIso)`; invalid/`NaN` time → "—"; computed time-until `<= 0` → "due"; `<= 1 min` → "in 1 min"; otherwise "in N min".
    - `delayVerdict(delayMin)`: magnitude `< 1` → "Running about on time"; `>= 1` → "Running ~N min behind"; `<= -1` → "Running ~N min ahead" (whole-minute magnitude).
    - `adjustmentVerdict(adjustmentMin)`: magnitude `< 1` → "About as scheduled"; `>= 1` → "~N min slower than scheduled"; `<= -1` → "~N min faster than scheduled".
    - `formatDelayShort(delayMin)`: magnitude `< 1` → "on time"; `>= 1` → "N min late"; `<= -1` → "N min early".
    - Keep all functions deterministic; the caller passes `now` (no internal clock). Do NOT touch `PredictionPanel.tsx` or `Dashboard.tsx`.
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

  - [ ]* 1.2 Write property test for sub-minute on-time band
    - **Property 1: Sub-minute delay reads as on time**
    - Use `fast-check`, minimum 100 iterations, tagged `Feature: prediction-panel-redesign, Property 1: Sub-minute delay reads as on time`, in `frontend/src/lib/predictionText.test.ts`.
    - _Requirements: 3.1, 3.3_

  - [ ]* 1.3 Write property test for delay verdict direction and rounding
    - **Property 2: Delay verdict direction and rounding**
    - `fast-check`, minimum 100 iterations, tagged `Feature: prediction-panel-redesign, Property 2: Delay verdict direction and rounding`.
    - _Requirements: 3.1_

  - [ ]* 1.4 Write property test for adjustment verdict direction and band
    - **Property 3: Adjustment verdict direction and band**
    - `fast-check`, minimum 100 iterations, tagged `Feature: prediction-panel-redesign, Property 3: Adjustment verdict direction and band`.
    - _Requirements: 3.2_

  - [ ]* 1.5 Write property test for no negative zero in output
    - **Property 4: No negative zero in formatted output**
    - `fast-check`, minimum 100 iterations, tagged `Feature: prediction-panel-redesign, Property 4: No negative zero in formatted output`; cover `formatMinutesRounded`, `formatDelayShort`, `delayVerdict`, `adjustmentVerdict`, `formatTimeUntil`.
    - _Requirements: 3.4_

  - [ ]* 1.6 Write property test for time-until "due"/dash handling
    - **Property 5: Time-until past or present reads "due"; invalid reads dash**
    - `fast-check`, minimum 100 iterations, tagged `Feature: prediction-panel-redesign, Property 5: Time-until past or present reads "due"; invalid reads dash`; include invalid ISO strings and timestamps `<= now`.
    - _Requirements: 3.5, 3.6_

  - [ ]* 1.7 Write unit tests for representative formatting examples
    - Cover representative inputs 0, 0.2, 0.6, 1, 3, -2, large values, and invalid ISO strings against each helper.
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

- [x] 2. Destination selector and Dashboard state
  - [x] 2.1 Implement the destination selector with downstream scoping
    - Add a destination control mirroring `RouteSelector`'s `StopSearchBar` scoping; options = `stops.slice(stops.findIndex(s => s.stop_id === originStopId) + 1)` (downstream only, excluding origin and earlier stops).
    - Disable the control until both a line and a stop are chosen; selecting a destination calls the Dashboard setter.
    - Mirror `RouteSelector`'s reconcile effect: a `useEffect` on `[stops]` that clears a `selectedDestination` whose `stop_id` is no longer in the active-direction stop list (direction flip).
    - _Requirements: 2.1_

  - [x] 2.2 Wire `selectedDestination` into Dashboard lifted state
    - Add `selectedDestination` (a `Stop | null` or its `stop_id`) in `Dashboard.tsx` with the same reset discipline as `selectedDeparture`.
    - In `handleLineChange`, also `setSelectedDestination(null)`; in `handleStopChange`, also `setSelectedDestination(null)` (covers direction flips that cascade through `handleStopChange`).
    - Pass `selectedDestination` (as a `stop_id`) down toward `PredictionPanel`.
    - _Requirements: 2.1_

  - [ ]* 2.3 Write property test for the downstream filter
    - **Property 6: Downstream filter excludes origin and earlier stops**
    - `fast-check`, minimum 100 iterations, tagged `Feature: prediction-panel-redesign, Property 6: Downstream filter excludes origin and earlier stops`; generate ordered stop lists and an origin index.
    - _Requirements: 2.1_

  - [ ]* 2.4 Write unit tests for selector enable/disable and reset behavior
    - Options are downstream-only; control is disabled until line+stop; destination clears on stop change and direction flip; Dashboard resets `selectedDestination` on line and stop change.
    - _Requirements: 2.1_

- [x] 3. Next ride block
  - [x] 3.1 Implement the Next ride block
    - Add a block that fetches `api.departures(routeId, stopId)` with a React Query call `enabled` only when `routeId` and `stopId` are present and polled on an overridable interval.
    - Pick the Upcoming_Departure: first departure in backend order with `isPast(dep, now) === false` (reuse `isPast` from `DeparturesPanel.tsx`; `now` injectable for tests).
    - Render time-until via `formatTimeUntil` and live delay via `formatDelayShort` colored by `delayColorClass` (positive red, negative yellow, zero slate).
    - Render a `DataStatusBadge` from `result.status`; show a "no upcoming departures" state when every departure is past.
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

  - [ ]* 3.2 Write unit tests for the Next ride block
    - Picks the first non-past departure; renders time-until and delay with the correct color class; renders the data-source badge for realtime vs mock vs stale; shows the empty state when all departures are past or none exist.
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

- [x] 4. Journey estimate block
  - [x] 4.1 Implement the Journey estimate block
    - Fetch `api.timeline(routeId, stopId)` (2-arg) in a React Query call additionally gated on a chosen `selectedDestination`.
    - Resolve origin = node with `is_current === true` (or `node[0]`, or the node whose `stop_id` matches the selected stop) and dest = node whose `stop_id` matches `selectedDestination`.
    - Compute duration = `new Date(dest.expected_arrival) - new Date(origin.expected_arrival)`, convert to minutes, format with `formatMinutesRounded`.
    - Show a pick-a-destination prompt when `selectedDestination` is null; show a graceful "not on this trip" note when the destination `stop_id` is absent from the nodes.
    - _Requirements: 2.2, 2.3, 2.4, 2.5_

  - [ ]* 4.2 Write property test for journey duration
    - **Property 7: Journey duration equals node arrival difference**
    - `fast-check`, minimum 100 iterations, tagged `Feature: prediction-panel-redesign, Property 7: Journey duration equals node arrival difference`; generate origin/destination arrival pairs.
    - _Requirements: 2.2, 2.3_

  - [ ]* 4.3 Write unit tests for the Journey estimate block
    - Shows the prompt when no destination; shows a whole-minute duration for a valid downstream destination; shows the not-on-this-trip note when the destination is absent from the nodes.
    - _Requirements: 2.2, 2.3, 2.4, 2.5_

- [x] 5. Reliability block
  - [x] 5.1 Implement the Reliability block
    - Fetch `api.predict(routeId, stopId)` in a React Query call `enabled` only when `routeId` and `stopId` are present.
    - Reframe the result with the Task 1 verdict helpers (`delayVerdict` / `adjustmentVerdict`) and render a `DataStatusBadge` from `result.status`.
    - Preserve graceful states: loading state while pending; "Prediction is currently unavailable." on query error; "Prediction unavailable." when `available === false`; when `weather_used === false` but `available === true`, still render the verdict and note only that weather input was missing (never hide for weather alone).
    - _Requirements: 3.1, 3.2, 3.3, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 5.3, 5.4, 5.5, 5.6_

  - [ ]* 5.2 Write unit tests for the Reliability block
    - Renders the verdict when `available` is true; still renders with a weather-missing note when `weather_used` is false; shows the unavailable state when `available` is false; shows the error state on query error; shows loading while pending.
    - _Requirements: 3.1, 3.2, 3.3, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 5.3, 5.4, 5.5, 5.6_

- [x] 6. Checkpoint - ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 7. Design-gated backend decision (approval gate)
  - [x] 7.1 Enforce the recorded no-backend-change decision
    - The design records NO backend change (frontend-only; tradeoff accepted). In the default path this task is a no-op: write no backend code.
    - IF any future decision flips to a backend change, STOP and request explicit user approval, restating the exact additive, backward-compatible change (envelope degrades rather than fails; backend suite stays green with added coverage) before any backend code is written. No backend code without approval.
    - _Requirements: 6.1, 6.2, 6.3, 6.7_

- [x] 8. Wire up the redesigned panel and verify
  - [x] 8.1 Compose the three blocks into PredictionPanel
    - Extend `PredictionPanelProps` with `selectedDestination: string | null` (and optional `selectedDeparture`), keeping `routeId`, `stopId`, optional `pollIntervalMs`.
    - Render a select-a-line-and-stop prompt (no fetching) when no line/stop is chosen; otherwise render Next ride, Journey estimate, and Reliability in order.
    - Thread `selectedDestination` from Dashboard into `PredictionPanel`; preserve all per-block graceful states.
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 2.1, 2.2, 2.3, 2.4, 2.5, 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

  - [ ]* 8.2 Update PredictionPanel.test.tsx and Dashboard.test.tsx
    - Update `PredictionPanel.test.tsx` for the new three-block structure and states; update `Dashboard.test.tsx` for the destination flow and `selectedDestination` reset on line/stop change and prop threading.
    - _Requirements: 1.1, 2.1, 5.1, 5.2_

  - [x] 8.3 Run the verification commands and fix regressions
    - From `frontend/`, run `npm run build` (`tsc -b && vite build`), `npm run test` (`vitest run`), and `npm run lint` (`eslint .`); fix any regressions until all three are green. Capture the exact commands and their results.
    - Do NOT create a git commit; keep the backend on port 8000 untouched; do not disturb the `arrival-timeline-selection-update` working-tree changes.
    - _Requirements: 6.4, 6.5, 6.6_

## Notes

- Tasks marked with `*` are optional (test sub-tasks) and can be skipped for a faster MVP; core implementation tasks are never optional.
- Each task references specific requirements for traceability.
- The module in Task 1 is built and fully tested first so every block can reuse pure, verified formatting helpers.
- Property tests use `fast-check` with a minimum of 100 iterations and are tagged with their design property number; unit tests cover specific examples, states, and edge cases.
- Task 7 is a decision/gate: the default path writes no backend code, and any flip to a backend change requires explicit user approval before coding.
- The checkpoint (Task 6) ensures incremental validation before wiring the panel together.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1"] },
    { "id": 1, "tasks": ["1.2", "1.3", "1.4", "1.5", "1.6", "1.7", "2.1", "2.2"] },
    { "id": 2, "tasks": ["2.3", "2.4", "3.1", "4.1", "5.1", "7.1"] },
    { "id": 3, "tasks": ["3.2", "4.2", "4.3", "5.2"] },
    { "id": 4, "tasks": ["8.1"] },
    { "id": 5, "tasks": ["8.2"] },
    { "id": 6, "tasks": ["8.3"] }
  ]
}
```
