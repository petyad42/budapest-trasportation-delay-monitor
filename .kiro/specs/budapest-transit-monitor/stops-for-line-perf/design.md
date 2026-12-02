# stops_for_line Performance Bugfix Design

## Overview

`GtfsRepository.stops_for_line(route_id)` resolves a route's stops by iterating over
every trip of the route and, for each trip, running `st[st["trip_id"] == trip_id]` —
a full linear scan of the entire `stop_times` DataFrame. On the live BKK feed
(`stop_times` ≈ 4.3M rows, a real route ≈ 1030 trips) this is O(trips × rows) and takes
~2 minutes per route, hanging every endpoint that resolves a route's stops.

The fix precomputes, once at load time, an index mapping each `trip_id` to its ordered
list of `stop_id`s (a single `groupby("trip_id")` over `stop_times`, ordered by
`stop_sequence`). `stops_for_line` then reads each trip's stops from that dict in O(1)
per trip instead of scanning the whole table. This turns per-route resolution into
O(trips + stops-on-those-trips) and removes all full-table scans from the hot path.

The public API, response shapes, ordering, de-duplication, empty-list-for-unknown-route
semantics, and the mock delegation path are all unchanged. Only the internal mechanism
for looking up a trip's stops changes.

## Glossary

- **Bug_Condition (C)**: The condition that triggers the bug — `stops_for_line(route_id)`
  is called for a known route whose trips reference a large `stop_times` table, so the
  per-trip `st[st["trip_id"] == trip_id]` scan runs once per trip over the full table.
- **Property (P)**: The desired behavior — `stops_for_line` resolves stops using
  precomputed per-trip lookups, performing zero full-table scans of `stop_times`, and
  returns the identical ordered, de-duplicated `list[Stop]`.
- **Preservation**: For every input that does NOT trigger the bug (unknown routes, the
  mock path, and the exact ordered/de-duplicated output for known routes including
  `route_shape`), the fixed code produces the same result as the original.
- **stops_for_line**: The method in `backend/gtfs_repository.py` that returns the stops
  served by a route, ordered by the representative trip's `stop_sequence` then first
  appearance across the route's other trips, de-duplicated.
- **representative trip (`_rep_trip`)**: Per-route trip with the most stops, used to seed
  the stop ordering so the full line is covered.
- **`_stop_ids_by_trip`**: The new load-time index this fix introduces — `trip_id` ->
  ordered `list[str]` of `stop_id`s (sorted by `stop_sequence`), replacing the per-trip
  full-table scans.

## Bug Details

### Bug Condition

The bug manifests when `stops_for_line(route_id)` is called on the live (non-mock) path
for a known route whose trips reference a large `stop_times` table. The method loops over
the route's trips and, per trip, evaluates `st[st["trip_id"] == trip_id]`, which scans
every row of `stop_times`. The total work is (number of trips) × (rows in `stop_times`),
independent of how many stops the route actually has.

**Formal Specification:**
```
FUNCTION isBugCondition(input)
  INPUT: input = (repo, route_id)
  OUTPUT: boolean

  RETURN NOT repo.is_mock
         AND route_id IN repo._trips_by_route          // known route
         AND repo._trips_by_route[route_id] is non-empty
         // resolving these stops currently performs one full stop_times
         // scan per trip -> O(trips * rows)
END FUNCTION
```

The performance-observable form of the bug: the number of full `stop_times` scans grows
with the number of trips on the route (one per trip). The fix must reduce this to zero
full-table scans at query time.

### Examples

- **Real route (bug):** route `0050` has ~1030 trips against a ~4.3M-row `stop_times`.
  `stops_for_line("0050")` performs ~1030 full-table scans (~128 s) instead of reading
  ~1030 small precomputed lists.
- **Synthetic exploration case (bug):** a `stop_times` fixture with N trips × M rows each.
  Current code scans the full N×M table once per trip → N full scans. A scan counter shows
  N `== trip_id` comparisons against the full frame.
- **Fixture route (no observable bug):** `R_TRAM` has 1 trip / 3 rows; the scan cost is
  trivial, which is exactly why the existing 203-test suite never surfaced the defect.
- **Unknown route (edge):** `stops_for_line("does-not-exist")` returns `[]` with no scans,
  before and after the fix.

## Expected Behavior

### Preservation Requirements

**Unchanged Behaviors:**
- `stops_for_line(route_id)` for a known route returns the same `list[Stop]` in the same
  order (representative trip's `stop_sequence` order, then first appearance across the
  route's other trips), de-duplicated.
- `stops_for_line(route_id)` for an unknown route returns an empty list.
- On mock-backed repositories (`is_mock` True), `stops_for_line` continues to delegate to
  `MockDataProvider.stops_for_line`, unchanged.
- `route_shape(route_id)` returns the same ordered `(lat, lon)` polyline (it is derived
  from `stops_for_line`).
- Public API endpoints return the same response shapes and stop scoping (a line returns
  only its own stops).

**Scope:**
All inputs that do NOT satisfy the bug condition must be completely unaffected. This
includes unknown routes, the mock path, and — for known routes — the exact contents and
order of the returned stop list. Only the internal lookup mechanism changes.

## Hypothesized Root Cause

Based on the bug analysis, the cause is well understood (not merely hypothesized):

1. **Per-trip full-table scan**: `stops_for_line` calls
   `st[st["trip_id"] == trip_id].sort_values("stop_sequence")` inside a loop over the
   route's trips. Each call builds a boolean mask over the entire `stop_times` frame, so
   cost is O(rows) per trip and O(trips × rows) per route.

2. **No load-time per-trip index**: `_build_indexes` precomputes `_routes_by_id`,
   `_stops_by_id`, `_trips_by_route`, and `_rep_trip`, but never precomputes each trip's
   ordered stops, so the query path is forced to re-derive them by scanning.

3. **Masked by small fixtures/mock**: Fixture and mock routes have few trips and tiny
   `stop_times` tables, so N×M is negligible and the defect is invisible to existing tests.

The fix targets cause (1) by eliminating query-time scans, via a new index that removes
cause (2).

## Correctness Properties

Property 1: Bug Condition - Precomputed Per-Trip Lookups (No Full-Table Scans)

_For any_ input where the bug condition holds (a known, non-mock route whose trips
reference a large `stop_times` table), the fixed `stops_for_line` SHALL resolve the
route's stops using precomputed per-trip lookups, performing zero full `stop_times`
scans (the number of full-table `== trip_id` scans is 0, independent of trip count),
while returning the same ordered, de-duplicated `list[Stop]`.

**Validates: Requirements 2.1, 2.2**

Property 2: Preservation - Identical Stops, Order, Scoping, and Mock Path

_For any_ input where the bug condition does NOT hold (unknown routes, the mock path,
and the exact output for known routes), the fixed `stops_for_line` SHALL produce the
same result as the original function — the same ordered, de-duplicated `list[Stop]`
for known routes, an empty list for unknown routes, unchanged mock delegation, and an
unchanged `route_shape` polyline and API stop scoping.

**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5**

## Fix Implementation

### Changes Required

**File**: `backend/gtfs_repository.py`

**Function(s)**: `_build_indexes` (add index) and `stops_for_line` (use index)

**Specific Changes**:

1. **Build a per-trip ordered stop index at load time** in `_build_indexes`:
   - Add `self._stop_ids_by_trip: dict[str, list[str]]`.
   - Populate it with a single pass over `stop_times`: sort by
     `["trip_id", "stop_sequence"]` once, then group by `trip_id` and collect the
     ordered `stop_id`s (as `str`) per trip. Equivalent single `groupby`:
     ```
     st_sorted = stop_times.sort_values(["trip_id", "stop_sequence"])
     grouped = st_sorted.groupby("trip_id")["stop_id"].apply(list)
     self._stop_ids_by_trip = {str(t): [str(s) for s in ids]
                               for t, ids in grouped.items()}
     ```
   - Guard the empty-`stop_times` case (return an empty dict), mirroring how
     `_rep_trip` guards `stop_times.empty`.
   - This reuses the same `stop_times` frame already read for `_rep_trip`, so no extra
     passes beyond the one sort+groupby; no new dependencies.

2. **Rewrite the per-trip lookup in `stops_for_line`** to read from the index instead of
   scanning:
   - Replace the inner helper's `st[st["trip_id"] == trip_id].sort_values("stop_sequence")`
     with `self._stop_ids_by_trip.get(trip_id, [])`.
   - Preserve the exact ordering logic: seed from the representative trip first, then
     iterate the route's remaining trips in their existing order, appending only unseen
     stop_ids (`seen` set), identical to today.
   - Keep the final projection through `_stops_by_id` (drops stops lacking coordinates),
     unchanged.

3. **Leave everything else untouched**: mock delegation (`if self._mock is not None`),
   unknown-route empty return, `route_shape`, `scheduled_stop_times`, and the public API.

### Why this preserves behavior

The new index yields, per trip, exactly the sequence
`st[st["trip_id"] == trip_id].sort_values("stop_sequence")["stop_id"]` produced today —
same rows, same `stop_sequence` order. Feeding these into the unchanged seed-then-first
appearance de-duplication loop reproduces the same `ordered_ids`, hence the same
`list[Stop]`. No behavior depends on the scanning mechanism itself.

## Testing Strategy

### Validation Approach

Two phases: first surface a counterexample proving the O(trips × rows) scan on the
UNFIXED code, then verify the fix removes the scans while preserving output.

The exploration test asserts a **bounded number of full `stop_times` scans** rather than a
wall-clock threshold, so it is deterministic and CI-safe. It works by wrapping/spying on
the `stop_times` DataFrame (or its `__eq__`/`__getitem__` path) with a counter that
increments each time a full-frame `== trip_id` mask is built. On the unfixed code the
counter equals the number of trips (≥ N, our large synthetic count); after the fix the
counter is 0. A secondary, non-asserting wall-clock observation may be recorded for
context but MUST NOT gate the test.

### Exploratory Bug Condition Checking

**Goal**: Surface a counterexample demonstrating that `stops_for_line` performs one full
`stop_times` scan per trip (O(trips × rows)) on the UNFIXED code. Confirm the root cause.

**Test Plan**: Build a synthetic GTFS repository with one route that has many trips
(e.g. N = 400) each visiting a handful of stops, so `stop_times` has N×M rows — large
enough that per-trip full scans are provably counted. Instrument the repository's
`stop_times` frame with a scan counter that increments on each full-frame boolean-mask
comparison against `trip_id`. Call `stops_for_line(route_id)` and assert the scan count is
bounded (e.g. `<= 1`, ideally `0`). On unfixed code the count equals N (≫ bound) → FAIL.

**Test Cases**:
1. **Scan-count bound**: With N trips, assert full-table `trip_id` scan count `<= 1`
   (will FAIL on unfixed code — observed count ≈ N).
2. **Correctness on the synthetic route**: assert the returned stop ids/order match the
   expected union (independent of the fix; guards against a fix that changes output).
3. **Secondary wall-clock observation (non-asserting)**: record elapsed time for context.

**Expected Counterexamples**:
- On unfixed code, the scan counter reads N (one full `stop_times` scan per trip),
  confirming O(trips × rows).
- Possible causes: per-trip boolean masking over the full frame; absence of a load-time
  per-trip index.

### Fix Checking

**Goal**: Verify that for all inputs where the bug condition holds, the fixed function
resolves stops with zero full-table scans and returns the correct stops.

**Pseudocode:**
```
FOR ALL input WHERE isBugCondition(input) DO
  scans := 0
  result := stops_for_line_fixed(input.route_id)   // with scan counter
  ASSERT scans == 0
  ASSERT result == expected_ordered_dedup_stops(input.route_id)
END FOR
```

### Preservation Checking

**Goal**: Verify that for all inputs where the bug condition does NOT hold, the fixed
function returns the same result as the original.

**Pseudocode:**
```
FOR ALL input WHERE NOT isBugCondition(input) DO
  ASSERT stops_for_line_original(input) == stops_for_line_fixed(input)
END FOR
```

**Testing Approach**: Property-based-style coverage over the existing fixture routes plus
the mock path. Because the original behavior is fully captured by the existing 203-test
suite (ordering, scoping, shared stops, unknown route, mock delegation, route_shape), the
strongest preservation guarantee is that the entire suite continues to pass unchanged,
augmented with explicit new preservation assertions.

**Test Plan**: Observe outputs on the fixture repo before the fix (already encoded by
existing tests), then assert the fixed code reproduces them exactly.

**Test Cases**:
1. **Ordering/de-dup preservation**: `stops_for_line("R_TRAM")` → `["STA","STB","STC"]`;
   `stops_for_line("R_BUS")` → `["STB","STD"]` (unchanged).
2. **Unknown-route preservation**: `stops_for_line("does-not-exist")` → `[]`.
3. **Mock-path preservation**: mock repo delegates to `MockDataProvider.stops_for_line`.
4. **route_shape preservation**: `route_shape("R_TRAM")` polyline unchanged.
5. **Multi-trip union preservation**: a fixture route with several trips of differing
   stop sets yields the representative-first, then-first-appearance order, de-duplicated.

### Unit Tests

- Per-trip index built correctly (trip_id -> ordered stop_ids) including empty-stop_times.
- `stops_for_line` reads from the index and returns correct stops/order.
- Edge cases: unknown route, empty route, mock path.

### Property-Based Tests

- Exploration: over a synthetic many-trip route, full-table scan count is bounded (0/≤1).
- Preservation: for all fixture routes, fixed output equals originally-observed output.

### Integration Tests

- The existing API-level tests (`api_test.py`, `departure_service_test.py`, etc.) continue
  to pass, confirming endpoints, response shapes, and stop scoping are unchanged.
