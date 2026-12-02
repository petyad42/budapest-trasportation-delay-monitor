# Implementation Plan

## Overview

This plan fixes the bug where the arrival timeline does not reflect the selected departure. It follows the exploratory bugfix workflow: write a bug-condition exploration test and preservation tests BEFORE the fix, then thread an optional `trip_id` through the backend and frontend so the timeline anchors on the selected trip, and finally verify the fix works without regressions. Tasks 1 and 2 establish the test baseline on unfixed code; Task 3 implements the fix and re-runs those tests; Task 4 adds targeted unit coverage; Task 5 is the final green checkpoint.

## Task Dependency Graph

Task 1 (bug-condition exploration test) and Task 2 (preservation property tests) are written first and are independent of each other. Task 3 (the fix) depends on both. Within Task 3, the implementation subtasks run in order (3.1 → 3.2 → 3.3 → 3.4), then 3.5 re-runs the Task 1 tests and 3.6 re-runs the Task 2 tests. Task 4's unit-coverage subtasks depend on the Task 3 implementation. Task 5 (checkpoint) depends on both Task 3 and Task 4.

```
1 (bug-condition exploration test)   2 (preservation property tests)
                 \                   /
                  \                 /
                   v               v
                 3 (fix: thread optional trip_id)
                   |
                   v
                 4 (targeted unit coverage)
                   |
       3 ----------+
        \          |
         v         v
                 5 (final green checkpoint)
```

```json
{
  "waves": [
    { "wave": 1, "tasks": [1, 2] },
    { "wave": 2, "tasks": [3] },
    { "wave": 3, "tasks": [4] },
    { "wave": 4, "tasks": [5] }
  ]
}
```

Explicit dependency list:

- Task 1 → (independent; no prerequisites)
- Task 2 → (independent; no prerequisites)
- Task 3 → depends on Task 1, Task 2
  - 3.1 → (first implementation subtask)
  - 3.2 → depends on 3.1
  - 3.3 → depends on 3.2
  - 3.4 → depends on 3.3
  - 3.5 → depends on 3.4; re-runs Task 1 tests
  - 3.6 → depends on 3.5; re-runs Task 2 tests
- Task 4 → depends on Task 3 (implementation subtasks 3.1–3.4)
- Task 5 → depends on Task 3 and Task 4

## Tasks

- [ ] 1. Write bug condition exploration test (BEFORE implementing the fix)
  - **Property 1: Bug Condition** - Timeline reflects the selected departure
  - **CRITICAL**: This test MUST FAIL on unfixed code - failure confirms the bug exists
  - **DO NOT attempt to fix the test or the code when it fails**
  - **NOTE**: This test encodes the expected behavior - it will validate the fix when it passes after implementation
  - **GOAL**: Surface counterexamples that demonstrate the bug exists (downstream timeline does not reflect the selected departure; no re-fetch on selection change; backend has no way to anchor on the selected trip)
  - **Scoped PBT Approach**: For the deterministic frontend cases, scope the property to concrete selected departures (one late `delay_min > 0`, one early `delay_min < 0`, two distinct `trip_id`s for the same route+stop). For the backend, scope to a stubbed repo/snapshot with a known trip `T`.
  - Add backend test(s) in `backend/prediction_service_test.py`:
    - Call `arrival_timeline(route_id, stop_id, trip_id="T")` with a stubbed repo/snapshot and assert the returned nodes are anchored on `T`'s schedule and `T`'s delay (from design Fix Implementation #1 / Testing Strategy "Backend honors trip_id"). On UNFIXED code the `trip_id` parameter does not exist — expect failure.
  - Add frontend test(s) in `frontend/src/components/ArrivalTimeline.test.tsx`:
    - Render with a late `selectedDeparture`; assert downstream node times (not only the head node) reflect that trip and are colored for the late sign (from design "Downstream reflects selection").
    - Render with `selectedDeparture` trip `T1`, then `T2` for the same route+stop; assert the rendered node times differ and that `api.timeline` was invoked with each `trip_id` (from design "Switching departures refetches").
  - The test assertions encode the Expected Behavior from requirements 2.1, 2.2, 2.3, 2.4.
  - Run tests on UNFIXED code: `pytest` from `backend/` and `npm test` from `frontend/`
  - **EXPECTED OUTCOME**: Tests FAIL (this is correct - it proves the bug exists: downstream nodes identical across selections, no re-fetch, no backend `trip_id` support)
  - Document counterexamples found (e.g., "downstream node times identical for T1 and T2", "api.timeline called without trip_id while a departure is selected", "arrival_timeline has no trip_id parameter")
  - Mark task complete when tests are written, run, and failure is documented
  - _Requirements: 2.1, 2.2, 2.3, 2.4_

- [ ] 2. Write preservation property tests (BEFORE implementing the fix)
  - **Property 2: Preservation** - Non-selection behavior unchanged
  - **IMPORTANT**: Follow observation-first methodology — observe behavior on UNFIXED code, then assert it
  - Observe and record on UNFIXED code, then encode as tests:
    - Backend `backend/prediction_service_test.py`: `arrival_timeline(..., trip_id=None)` returns the same auto-picked timeline as `arrival_timeline(...)` does today; the `is_mock` short-circuit and the no-upcoming-trip degrade path are unchanged (head node `is_current` invariant preserved).
    - Frontend `frontend/src/components/ArrivalTimeline.test.tsx`: with `selectedDeparture == null`, the fetched/rendered timeline equals the pre-fix default (auto-picked trip, current stop first, downstream by `stop_sequence`); loading, error, and empty-state messages render for their states; `api.timeline` is called WITHOUT a `trip_id` when no departure is selected (request shape unchanged).
    - Frontend `frontend/src/components/DeparturesPanel.test.tsx`: selecting a departure still highlights the row and `onSelectDeparture` still toggles.
    - Frontend `frontend/src/components/Dashboard.test.tsx`: with no line/stop selected, the "Select a line and stop" prompt renders and no timeline is fetched.
    - On-time styling: an on-time departure (`delay_min == 0`) renders its arrival time with the default (non-colored) styling.
  - **Testing Approach**: Property-based testing is recommended for the no-selection and degrade paths — generate many route/stop/no-selection inputs and assert the fixed timeline equals the original, catching edge cases manual tests miss.
  - Run tests on UNFIXED code: `pytest` from `backend/` and `npm test` from `frontend/`
  - **EXPECTED OUTCOME**: Tests PASS (this confirms the baseline behavior to preserve)
  - Mark task complete when tests are written, run, and passing on unfixed code
  - _Requirements: 2.5, 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 3. Fix: thread an optional `trip_id` through backend and frontend so the timeline reflects the selected departure

  - [ ] 3.1 Backend — add `trip_id` support to `arrival_timeline`
    - In `backend/prediction_service.py`, add an optional keyword parameter `trip_id: Optional[str] = None` to `arrival_timeline`.
    - Add a helper `_trip_from_id(route_id, trip_id, stop_id, now, snapshot)` mirroring the inner body of `_next_trip_from_stop`: fetch `rows = self._repo.trip_schedule(trip_id)`, locate `stop_id`'s index in `rows`, compute `delay_seconds` via `_lookup_trip_delay(delay_index, trip_id, stop_id, seq)`, and return `(rows, start_idx, delay_seconds)`.
    - When `trip_id` is provided and resolvable, anchor on that trip; the node-building loop (`expected = scheduled + delay`, `is_current = (offset == 0)`) stays unchanged so the shape matches an auto-picked timeline.
    - **Degrade, never error (envelope invariant):** if `trip_id` is `None`, or `trip_schedule(trip_id)` is empty, or `stop_id` is not in that trip's rows, fall back to `_next_trip_from_stop(...)`; if that is also `None`, fall back to the mock timeline. Keep the `self._repo.is_mock` short-circuit and all other degrade paths intact. Introduce no new exception path.
    - _Bug_Condition: isBugCondition(X) where X.routeId != null AND X.stopId != null AND X.selectedDeparture != null_
    - _Expected_Behavior: arrival_timeline anchors on the supplied trip; expected = scheduled + delay applied uniformly to every node_
    - _Preservation: trip_id None/unknown/stop-not-in-trip degrades to today's auto-pick; mock and no-upcoming-trip paths unchanged_
    - _Requirements: 2.1, 2.2, 2.5_

  - [ ] 3.2 Backend — forward `trip_id` through `GET /api/timeline`
    - In `backend/api.py`, add `trip_id: Optional[str] = Query(default=None)` to the `/timeline` endpoint.
    - Pass it through: `services.predictions.arrival_timeline(route_id, stop_id, snapshot=snapshot, lat=lat, lon=lon, trip_id=trip_id)`.
    - Leave the response envelope and `source`/`stale` logic unchanged. An unknown `trip_id` returns HTTP 200 with the auto-picked timeline (degrade, do not fail).
    - _Bug_Condition: isBugCondition(X) — selected departure's trip_id reaches the backend_
    - _Expected_Behavior: endpoint forwards trip_id to arrival_timeline; 200 envelope preserved_
    - _Preservation: unknown trip_id -> 200 auto-picked timeline, no error path_
    - _Requirements: 2.1, 3.3_

  - [ ] 3.3 Frontend — add optional `tripId` to the API client
    - In `frontend/src/lib/api.ts`, change the signature to `timeline(routeId: string, stopId: string, tripId?: string)` and include `trip_id: tripId` in the params object.
    - Rely on `buildUrl` dropping `undefined`/`null` params so the default (no-selection) request URL is byte-for-byte identical to today.
    - No change to `frontend/src/lib/types.ts` (`TimelineNode` schema is intentionally not extended).
    - _Bug_Condition: isBugCondition(X) — selected trip_id is sent to the backend_
    - _Expected_Behavior: timeline() sends trip_id when provided_
    - _Preservation: when tripId is omitted the request URL equals today's /api/timeline?route_id&stop_id_
    - _Requirements: 3.1_

  - [ ] 3.4 Frontend — re-fetch per trip and render all nodes from the backend in `ArrivalTimeline`
    - In `frontend/src/components/ArrivalTimeline.tsx`, change the React Query key to `["timeline", routeId, stopId, selectedDeparture?.trip_id ?? null]` and the `queryFn` to call `api.timeline(routeId, stopId, selectedDeparture?.trip_id)`. Keep `enabled` gating on `routeId != null && stopId != null`.
    - Remove the head-only override in `TimelineRow` (the `node.is_current && selectedDeparture != null` branch); every node renders its backend-provided `node.expected_arrival`.
    - Coloring: when `selectedDeparture != null`, color the arrival times via `delayColorClass(selectedDeparture.delay_min)` (late = red, early = yellow, on-time = default `text-slate-600`); when `selectedDeparture == null`, use the existing default `text-slate-600` for all nodes. Leave the head node's "Current stop" label and marker styling untouched.
    - _Bug_Condition: isBugCondition(X) — a departure is selected for a chosen route+stop_
    - _Expected_Behavior: query key includes trip_id so selection drives a re-fetch; all nodes show the selected trip's times; coloring matches delay_min sign_
    - _Preservation: no selection -> key omits trip, default timeline, default slate styling; on-time -> default styling_
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 3.5_

  - [ ] 3.5 Verify bug condition exploration test now passes
    - **Property 1: Expected Behavior** - Timeline reflects the selected departure
    - **IMPORTANT**: Re-run the SAME tests from task 1 - do NOT write new tests
    - Run `pytest` from `backend/` and `npm test` from `frontend/`
    - **EXPECTED OUTCOME**: Tests PASS (confirms the timeline now reflects the selected departure across all nodes, re-fetches on selection change, and the backend honors `trip_id`)
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

  - [ ] 3.6 Verify preservation tests still pass
    - **Property 2: Preservation** - Non-selection behavior unchanged
    - **IMPORTANT**: Re-run the SAME tests from task 2 - do NOT write new tests
    - Run `pytest` from `backend/` and `npm test` from `frontend/`
    - **EXPECTED OUTCOME**: Tests PASS (confirms no regressions in the no-selection, prompt, loading/error/empty, highlighting, on-time, and degrade paths)
    - _Requirements: 2.5, 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 4. Add remaining targeted unit coverage from the design's Testing Strategy

  - [ ] 4.1 Backend `/api/timeline` endpoint coverage
    - In `backend/api_test.py`, assert `GET /api/timeline?route_id=...&stop_id=...&trip_id=T` forwards `trip_id` to `arrival_timeline` and returns 200; assert an unknown `trip_id` returns 200 with the auto-picked timeline (no error path).
    - _Requirements: 3.3, 3.6_

  - [ ] 4.2 Backend `arrival_timeline` fallback coverage
    - In `backend/prediction_service_test.py`, assert `arrival_timeline(..., trip_id=None)` equals today's auto-pick result and that an unknown `trip_id` equals the auto-picked result; confirm the mock-repo and no-upcoming-trip degrade paths are unchanged (head `is_current` invariant holds).
    - _Requirements: 2.5, 3.6_

  - [ ] 4.3 Frontend Dashboard flow coverage (confirm `Dashboard.tsx` needs NO change)
    - In `frontend/src/components/Dashboard.test.tsx`, assert that selecting a departure flows its `trip_id` into `ArrivalTimeline`, and that changing the line or stop clears the selection and restores the default timeline. Confirm `frontend/src/components/Dashboard.tsx` requires no code change (it already owns and resets `selectedDeparture`).
    - _Requirements: 2.5, 3.1, 3.6_

  - [ ] 4.4 Frontend DeparturesPanel selection coverage
    - In `frontend/src/components/DeparturesPanel.test.tsx`, confirm selection highlighting and the `onSelectDeparture` toggle are preserved.
    - _Requirements: 3.4, 3.6_

  - [ ] 4.5 Frontend API client coverage
    - In `frontend/src/lib/api.test.ts`, assert `api.timeline(routeId, stopId, tripId)` includes `trip_id` in the request and that omitting `tripId` produces a request URL identical to today's (`trip_id` dropped).
    - _Requirements: 3.1, 3.6_

- [ ] 5. Checkpoint — Verify everything is green (no commit)
  - Run the full backend suite: `pytest` from `backend/` (or `pytest backend/` from the repo root).
  - Run the full frontend suite: from `frontend/` run `npm run build`, then `npm test`, then `npm run lint`.
  - All backend and frontend tests, the build, and lint MUST be green. Fix any regressions surfaced, then re-run.
  - Capture the exact commands run and their results.
  - **DO NOT commit any changes.** Leave the working tree for the user to review.
  - If questions arise, ask the user.
  - _Requirements: 3.6_

## Notes

- **Workflow**: Exploratory bugfix (bug-condition methodology). Exploration and preservation tests are standalone tasks written BEFORE the fix; the implementation re-runs the same tests rather than writing new ones.
- **Property hover status**: Property 1 (Bug Condition / Expected Behavior) tracks the exploration test from Task 1 through its re-run in 3.5. Property 2 (Preservation) tracks the preservation tests from Task 2 through their re-run in 3.6.
- **Expected test outcomes**: Task 1 tests FAIL on unfixed code (confirming the bug); Task 2 tests PASS on unfixed code (establishing the baseline). After the fix, both pass.
- **Envelope invariant**: The backend must degrade (fall back to auto-pick, then mock) for `None`/unknown/stop-not-in-trip `trip_id` and must never introduce a new error path; an unknown `trip_id` returns HTTP 200.
- **No schema change**: `TimelineNode` in `frontend/src/lib/types.ts` and the response envelope are intentionally left unchanged.
- **No commit**: Task 5 leaves the working tree for user review.
