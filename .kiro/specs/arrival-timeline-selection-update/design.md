# Arrival Timeline Selection Update Bugfix Design

## Overview

The arrival timeline is supposed to show the expected arrival times — at the current stop and every downstream stop — for the departure the user picks in the departures panel. Today it does not. When a departure is selected, only the single current (head) node updates its time and color (`node.is_current && selectedDeparture != null`); every downstream node keeps rendering the fixed `node.expected_arrival` that was fetched for the *auto-picked* next trip. Switching departures does not re-fetch, because the React Query key (`["timeline", routeId, stopId]`) does not include the selected trip. The result: the timeline looks identical no matter which departure is chosen, and the chosen trip's delay/early condition is hidden beyond the first stop.

The fix is **backend-aware**: the timeline is already anchored on exactly one real trip inside the backend, and that trip's live delay is applied uniformly to every node (`expected = scheduled + delay`). We extend that same code path to accept a caller-supplied `trip_id`, thread the selected departure's `trip_id` through the frontend API client and the React Query key so selection drives a re-fetch, and let the backend return the correct per-trip timetable for the chosen trip. When no departure is selected (or the trip is unknown), the backend falls back to its existing auto-pick behavior, so the default timeline is byte-for-byte unchanged.

This approach keeps a single source of truth for arrival-time computation (the backend). The rejected alternative — deriving a uniform offset on the frontend from `selectedDeparture.delay_min` — is discussed in [Rejected Alternative](#rejected-alternative-frontend-only-uniform-offset).

## Glossary

- **Bug_Condition (C)**: A route and stop are chosen AND a specific departure is selected (`routeId != null && stopId != null && selectedDeparture != null`). Under C the timeline fails to reflect the selected departure beyond the head node.
- **Property (P)**: The desired behavior under C — the rendered timeline reflects the selected departure's arrival times across the affected nodes, with coloring consistent with that departure's delay sign.
- **Preservation**: Behavior under `¬C` (no departure selected, or no route/stop chosen) must be identical before and after the fix — same default timeline, same prompt, same loading/error/empty states, same departures-panel highlighting, same on-time styling.
- **F / F'**: The original (unfixed) and fixed timeline derivation+rendering, end to end (frontend render + backend `arrival_timeline`).
- **`arrival_timeline`**: The method in `backend/prediction_service.py` that returns `list[TimelineNode]`. It anchors on one real trip chosen by `_next_trip_from_stop` and applies that trip's live `delay_seconds` to every node.
- **`_next_trip_from_stop`**: Internal method in `backend/prediction_service.py` that auto-picks the next real trip serving the stop and returns `(trip_rows, start_index, delay_seconds)`. `trip_id` is already in scope in its loop (`trips_for_route_on_date` -> `trip_schedule`).
- **`api.timeline`**: The frontend client in `frontend/src/lib/api.ts` that GETs `/api/timeline?route_id&stop_id` and unwraps the envelope. Query params that are `undefined`/`null` are dropped by `buildUrl`.
- **`selectedDeparture`**: The `Departure` the user picked, owned by `Dashboard.tsx`, carrying `trip_id`, `scheduled`, `delay_min`, `expected`. Positive `delay_min` = late, negative = early/rush, zero = on time.
- **`delayColorClass(delayMin)`**: In `frontend/src/lib/colors.ts` — `> 0` red (`text-red-600`), `< 0` yellow (`text-yellow-500`), `0` slate (default).

## Bug Details

### Bug Condition

The bug manifests when a route and stop are selected AND a specific departure is selected in the departures panel. In that state the timeline is either not re-fetched for the chosen trip (the React Query key omits the trip, so the cached auto-picked timeline is reused) or only the current (head) node is overridden client-side while all downstream nodes keep showing the auto-picked trip's times. Either way, the displayed downstream times do not reflect the selected departure.

**Formal Specification:**
```
FUNCTION isBugCondition(input)
  INPUT: input of type { routeId, stopId, selectedDeparture }
  OUTPUT: boolean

  RETURN input.routeId <> null
         AND input.stopId <> null
         AND input.selectedDeparture <> null
         AND renderedTimelineReflectsOnly(headNode, input.selectedDeparture)
         AND NOT downstreamNodesReflect(input.selectedDeparture)
END FUNCTION
```

### Examples

- **Late trip, downstream unaffected**: Select a departure with `delay_min = +6`. Expected: the head node and all downstream nodes show that trip's arrivals shifted ~6 min late, colored red. Actual: only the head node turns red/updates; downstream nodes show the auto-picked trip's unshifted times in slate.
- **Switching departures**: Select departure A (`trip_id = T1`), then select departure B (`trip_id = T2`) for the same route+stop. Expected: downstream times change from T1's to T2's. Actual: downstream times are identical for A and B (no re-fetch — same query key).
- **Early trip**: Select a departure with `delay_min = -3`. Expected: the affected arrival times show the early/yellow indication across the timeline. Actual: only the head node shows yellow; downstream nodes stay slate at the auto-picked times.
- **Edge case — clearing selection**: Toggle the selected departure off. Expected (and preserved): the default auto-picked timeline is shown; the list is never empty.

## Expected Behavior

### Preservation Requirements

**Unchanged Behaviors:**
- 3.1 When no departure is selected, the default timeline for the route+stop is shown — current stop first, then downstream stops in `stop_sequence` order.
- 3.2 When neither a line nor a stop is selected, the "Select a line and stop" prompt is shown and no timeline is fetched.
- 3.3 Loading, error, and empty-state messages continue to render for the respective states.
- 3.4 Selecting a departure continues to highlight that departure correctly in the departures panel.
- 3.5 An on-time departure (`delay_min == 0`) renders its arrival time with the default (non-colored) styling.
- 3.6 The existing frontend test suite (`ArrivalTimeline.test.tsx`, `DeparturesPanel.test.tsx`, `Dashboard.test.tsx`) continues to pass, with added coverage for the corrected per-departure behavior.

**Scope:**
All inputs where `isBugCondition` is false must be completely unaffected by this fix. This includes:
- No departure selected (`selectedDeparture == null`) — `api.timeline` is called without `trip_id`, backend auto-picks, result is identical to today.
- No route or stop selected — the component does not fetch at all (`enabled` stays false).
- Loading / error / empty states — rendered exactly as before.

The actual correct behavior under the bug condition is specified in [Correctness Properties](#correctness-properties) (Property 1). This section fixes what must *not* change.

## Hypothesized Root Cause

The defect has two cooperating causes, both well understood from the code:

1. **The timeline is never re-fetched per trip (frontend).** `ArrivalTimeline`'s `useQuery` key is `["timeline", routeId, stopId]` and `queryFn` calls `api.timeline(routeId, stopId)` — the selected trip is not part of either. React Query therefore serves the cached timeline for the auto-picked trip and never refetches when `selectedDeparture` changes.

2. **Only the head node is overridden (frontend).** `TimelineRow` applies the selection only when `node.is_current && selectedDeparture != null`, using `selectedDeparture.expected` and `delayColorClass(selectedDeparture.delay_min)`. Every downstream node unconditionally renders `node.expected_arrival` in `text-slate-600`.

3. **The backend cannot be told which trip to use (backend).** `GET /timeline` accepts only `route_id`, `stop_id`, `lat`, `lon`; `arrival_timeline` always auto-picks via `_next_trip_from_stop`. There is no way for the caller to anchor on the selected departure's trip, so even a correct re-fetch could not return that trip's times today.

The backend already computes a correct per-trip timeline (`expected = scheduled + delay`, delay uniform across nodes). The missing piece is a way to *select the trip*, plus the frontend wiring to send it and refetch on change.

## Correctness Properties

Property 1: Bug Condition - Timeline reflects the selected departure

_For any_ input where the bug condition holds (`isBugCondition` returns true), the fixed system SHALL render an arrival timeline whose node times correspond to the selected departure's trip across all affected nodes (not only the head node), SHALL re-fetch and update when the selected departure changes to a different trip for the same route+stop, and SHALL color the affected times consistently with the selected departure's `delay_min` sign (late = red, early = yellow, on-time = default).

**Validates: Requirements 2.1, 2.2, 2.3, 2.4**

Property 2: Preservation - Non-selection behavior unchanged

_For any_ input where the bug condition does NOT hold (`isBugCondition` returns false) — no departure selected, or no route/stop chosen — the fixed system SHALL produce exactly the same result as the original system: the default auto-picked timeline (current stop first, downstream by `stop_sequence`), the "Select a line and stop" prompt, the loading/error/empty states, the departures-panel highlighting, and on-time (default) styling are all preserved. When a selection is cleared or the line/stop changes, the system SHALL fall back to the default timeline so it is never empty.

**Validates: Requirements 2.5, 3.1, 3.2, 3.3, 3.4, 3.5**

## Fix Implementation

### Changes Required

The fix threads an optional `trip_id` from the selected departure through the frontend API client and React Query key down to a backend `arrival_timeline` that honors it. When `trip_id` is absent or unknown, every layer degrades to today's auto-pick behavior.

#### 1. Backend — `backend/prediction_service.py`

**Function**: `arrival_timeline`

- Add an optional keyword parameter `trip_id: Optional[str] = None`.
- When `trip_id` is provided, anchor on that specific trip instead of auto-picking:
  - Add a helper (e.g. `_trip_from_id(route_id, trip_id, stop_id, now, snapshot)`) that mirrors the inner body of `_next_trip_from_stop`: fetch `rows = self._repo.trip_schedule(trip_id)`, locate `stop_id`'s index in `rows`, compute `delay_seconds` via `_lookup_trip_delay(delay_index, trip_id, stop_id, seq)`, and return `(rows, start_idx, delay_seconds)`.
  - Optionally confirm the trip belongs to the route via `trips_for_route_on_date(route_id, service_date)` for safety, but do not hard-fail if it is not found there.
- **Degrade, never error (project envelope invariant):** if `trip_id` is `None`, or `trip_schedule(trip_id)` is empty, or `stop_id` is not in that trip's rows, fall back to the existing `_next_trip_from_stop(...)` auto-pick. If that is also `None`, fall back to the mock timeline. No new exception path is introduced.
- The node-building loop below the anchor is unchanged (`expected = scheduled + delay`, `is_current = (offset == 0)`), so a specified trip yields the same shape as an auto-picked one — only the anchoring trip differs.
- Keep the `self._repo.is_mock` short-circuit (mock timeline) and all other degrade paths intact.

#### 2. Backend — `backend/api.py`

**Endpoint**: `GET /api/timeline`

- Add `trip_id: Optional[str] = Query(default=None)`.
- Pass it through: `services.predictions.arrival_timeline(route_id, stop_id, snapshot=snapshot, lat=lat, lon=lon, trip_id=trip_id)`.
- The response envelope and `source`/`stale` logic are unchanged. An unknown `trip_id` returns HTTP 200 with the auto-picked timeline (degrade, do not fail — consistent with the module's documented principle).

#### 3. Models / types — no schema change

- `TimelineNode` (both `backend/models.py` Pydantic and `frontend/src/lib/types.ts`) is **not** extended. No new field (no `trip_id`, no per-node `delay`) is required: the backend already bakes the trip's delay into each node's `expected_arrival`, and the frontend colors by the selected departure's `delay_min`. Keeping the schema stable minimizes blast radius and preserves `models_test.py` / `mock_data_test.py` expectations. This is the recommended choice.

#### 4. Frontend — `frontend/src/lib/api.ts`

**Function**: `api.timeline`

- Change the signature to `timeline(routeId: string, stopId: string, tripId?: string)`.
- Include `trip_id: tripId` in the params object. `buildUrl` already drops `undefined`/`null` params, so when `tripId` is omitted the request URL is byte-for-byte identical to today (`/api/timeline?route_id&stop_id`), preserving default behavior.

#### 5. Frontend — `frontend/src/components/ArrivalTimeline.tsx`

**Component**: `ArrivalTimeline` and `TimelineRow`

- **Re-fetch on selection:** change the query key to include the selected trip:
  `queryKey: ["timeline", routeId, stopId, selectedDeparture?.trip_id ?? null]`,
  and the `queryFn` to call `api.timeline(routeId, stopId, selectedDeparture?.trip_id)`. Changing or clearing the selection now changes the key and triggers a fetch/cache-read for the correct trip. (`enabled` still gates on `routeId != null && stopId != null`.)
- **Render all nodes from the backend:** remove the head-only override in `TimelineRow`. Every node renders its backend-provided `node.expected_arrival`, because the backend now returns the selected trip's per-node times across the whole timeline.
- **Coloring:** derive the color from the selected departure's `delay_min` sign and apply it to the affected timeline nodes:
  - When `selectedDeparture != null`, color the timeline's arrival times with `delayColorClass(selectedDeparture.delay_min)` (late = red, early = yellow, on-time = `text-slate-600`/default).
  - When `selectedDeparture == null`, use the existing default `text-slate-600` for all nodes — identical to today.

  **Why color by `selectedDeparture.delay_min` sign (chosen):** the backend applies one uniform `delay_seconds` to every node for the anchored trip, so a single sign describes the whole timeline for that trip; `TimelineNode` carries no per-node delay to color by instead, and adding one is out of scope (see item 3). This keeps coloring consistent with the existing delay palette (2.3, 2.4) and preserves on-time default styling (3.5). The head node's "Current stop" label and marker styling are untouched.

#### 6. Frontend — `frontend/src/components/Dashboard.tsx`

- No change required. Dashboard already owns `selectedDeparture`, resets it on line/stop change, and passes it to `ArrivalTimeline`. The reset-on-change behavior gives us 2.5/3.1 for free: when line/stop changes, `selectedDeparture` becomes null, the query key loses the trip, and the default timeline is fetched.

#### 7. Fallback path (2.5, 3.1, 3.2, 3.3)

When `selectedDeparture` is null, `api.timeline` is called without `trip_id`; the backend auto-picks and returns the default timeline — identical to today. The not-selected prompt (`enabled` false) and loading/error/empty states are untouched.

## Testing Strategy

### Validation Approach

Two phases. First, surface counterexamples that demonstrate the bug on the *unfixed* code (confirm the root cause: the timeline does not change when the selected departure changes). Then verify the fix makes the timeline reflect the selected trip while preserving all non-selection behavior.

### Exploratory Bug Condition Checking

**Goal**: Surface counterexamples that demonstrate the bug BEFORE implementing the fix, and confirm or refute the root-cause analysis. If refuted, re-hypothesize.

**Test Plan**: Drive `ArrivalTimeline` (and the backend `arrival_timeline`) with a route+stop and a selected departure, then with a *different* selected departure, and assert the rendered downstream node times change. Run on the UNFIXED code to observe the failure (downstream nodes identical regardless of selection; no refetch).

**Test Cases**:
1. **Downstream reflects selection**: Render with `selectedDeparture` = late trip; assert downstream node times are shifted/colored for that trip (will fail on unfixed code — only the head node updates).
2. **Switching departures refetches**: Render with trip T1, then T2 (same route+stop); assert the timeline nodes differ and `api.timeline` was called with each `trip_id` (will fail on unfixed code — key omits trip, no refetch).
3. **Backend honors trip_id**: Call `arrival_timeline(route_id, stop_id, trip_id=T)` with a stubbed repo/snapshot and assert the nodes are anchored on T's schedule and T's delay (will fail on unfixed code — param does not exist).
4. **Edge — unknown trip_id degrades**: Call `arrival_timeline(..., trip_id="does-not-exist")`; assert it returns the auto-picked timeline, not an error (will fail on unfixed code — param does not exist).

**Expected Counterexamples**:
- Downstream node times are identical for two different selected departures.
- `api.timeline` is invoked without a `trip_id` even when a departure is selected.
- Possible causes: query key omits trip; head-only render override; backend has no `trip_id` param.

### Fix Checking

**Goal**: Verify that for all inputs where the bug condition holds, the fixed function produces the expected behavior.

**Pseudocode:**
```
FOR ALL input WHERE isBugCondition(input) DO
  result := renderTimeline_fixed(input)   // frontend render over backend arrival_timeline(trip_id)
  ASSERT result reflects input.selectedDeparture across all affected nodes
  ASSERT coloring(result) matches sign(input.selectedDeparture.delay_min)
  ASSERT selecting a different departure for the same route/stop yields a different timeline
END FOR
```

### Preservation Checking

**Goal**: Verify that for all inputs where the bug condition does NOT hold, the fixed system produces the same result as the original.

**Pseudocode:**
```
FOR ALL input WHERE NOT isBugCondition(input) DO
  ASSERT renderTimeline_original(input) = renderTimeline_fixed(input)
END FOR
```

**Testing Approach**: Property-based testing suits preservation checking: it generates many route/stop/no-selection inputs across the domain, catches edge cases manual tests miss, and gives strong assurance that the no-selection path (and the degrade paths) are unchanged.

**Test Plan**: Observe default-timeline behavior on the UNFIXED code (no selection, prompt state, loading/error/empty, panel highlighting, on-time styling), then assert the fixed code matches it. Crucially assert that when `tripId` is omitted, the `api.timeline` request URL and the backend result equal today's.

**Test Cases**:
1. **No-selection timeline unchanged**: With `selectedDeparture == null`, the fetched/rendered timeline equals the pre-fix default (auto-picked trip, correct ordering).
2. **No fetch without route/stop**: With no line/stop, the prompt renders and no request is made.
3. **Loading/error/empty states unchanged**: Each state renders its existing message.
4. **Panel highlighting unchanged**: Selecting a departure still highlights the row in `DeparturesPanel`.
5. **On-time styling unchanged**: An on-time departure (`delay_min == 0`) renders default (non-colored) time.
6. **Backend fallback equals auto-pick**: `arrival_timeline(..., trip_id=None)` equals `arrival_timeline(...)` today; unknown `trip_id` equals the auto-picked result.

### Unit Tests

- `frontend/src/components/ArrivalTimeline.test.tsx`: query key includes `selectedDeparture?.trip_id ?? null`; `api.timeline` called with the trip id when selected and without it when null; all nodes render backend times; coloring follows `delay_min` sign (red/yellow/default); loading/error/empty states preserved.
- `frontend/src/components/DeparturesPanel.test.tsx`: selection highlighting preserved (3.4); `onSelectDeparture` still toggles.
- `frontend/src/components/Dashboard.test.tsx`: selecting a departure flows `trip_id` into the timeline; changing line/stop clears selection and restores the default timeline (2.5, 3.1).
- `backend/api_test.py`: `GET /api/timeline?...&trip_id=T` passes `trip_id` to `arrival_timeline` and returns 200; unknown `trip_id` returns 200 with the auto-picked timeline (no error path).
- `backend/prediction_service_test.py`: `arrival_timeline(trip_id=T)` anchors on T's schedule and delay; `trip_id=None` and unknown `trip_id` fall back to auto-pick; mock-repo and no-upcoming-trip degrade paths unchanged (Property 5 head invariant still holds).

### Property-Based Tests

- Generate random no-selection inputs (route/stop pairs) and assert the fixed timeline equals the original (preservation).
- Generate random selected departures with varied `delay_min` signs and assert the rendered coloring always matches the sign (red/yellow/default).
- Generate pairs of distinct trips for the same route+stop and assert the rendered timeline differs when the selection switches.

### Integration Tests

- Full dashboard flow: pick line + stop, select a departure, assert the timeline updates across all nodes; switch to another departure, assert it updates again; clear selection, assert the default timeline returns.
- Context switching: change line/stop and assert the selection clears and the default timeline is fetched (2.5, 3.1).
- Visual feedback: assert late selection colors the affected arrival times red and early selection yellow, consistent with the departures panel.

## Rejected Alternative: Frontend-only uniform offset

An alternative fix would keep the backend unchanged and, on the frontend, shift every `node.expected_arrival` by `selectedDeparture.delay_min` and color by its sign. Rejected because:

- **Duplicates backend logic.** It re-implements `expected = scheduled + delay` client-side, creating two sources of truth for arrival-time computation that can drift.
- **Approximation, not the real timetable.** The auto-picked trip's `scheduled` times are not the selected trip's scheduled times; applying the selected trip's delay to the wrong trip's base yields approximate, potentially wrong, downstream times. The backend-aware approach returns the *actual* operator timetable for the chosen trip.
- **Two sources of truth.** Any future change to how delay is applied would have to be mirrored in both places.

The backend-aware design reuses the exact per-trip computation the backend already performs, so the chosen trip's real times flow through unchanged.
