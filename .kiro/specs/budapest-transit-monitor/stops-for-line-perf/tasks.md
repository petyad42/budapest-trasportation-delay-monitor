# Implementation Plan

- [ ] 1. Write bug condition exploration test
  - **Property 1: Bug Condition** - Precomputed Per-Trip Lookups (No Full-Table Scans)
  - **CRITICAL**: This test MUST FAIL on unfixed code - failure confirms the O(trips × rows) bug exists
  - **DO NOT attempt to fix the test or the code when it fails**
  - **NOTE**: This test encodes the expected behavior - it will validate the fix when it passes after implementation
  - **GOAL**: Surface a counterexample that the current `stops_for_line` performs one full `stop_times` scan per trip
  - **Scoped PBT Approach**: Build a synthetic GTFS repo with one route having N trips (e.g. N=400), each visiting a few stops, so `stop_times` has N×M rows (from Bug Condition in design)
  - Instrument the repository's `stop_times` frame with a scan counter that increments on each full-frame boolean-mask `== trip_id` comparison
  - Assert the full-table scan count is bounded (`<= 1`, ideally `0`) - the assertion the design's Fix Checking specifies
  - Also assert the returned stop ids/order match the expected union (correctness independent of the fix)
  - Optionally record wall-clock time as a non-asserting secondary observation
  - Run test on UNFIXED code
  - **EXPECTED OUTCOME**: Test FAILS with scan count ≈ N (this is correct - it proves the bug exists)
  - Document the counterexample (observed scan count) to confirm root cause
  - Mark task complete when test is written, run, and failure is documented
  - _Requirements: 1.1, 1.2_

- [ ] 2. Write preservation tests (BEFORE implementing fix)
  - **Property 2: Preservation** - Identical Stops, Order, Scoping, and Mock Path
  - **IMPORTANT**: Follow observation-first methodology
  - Observe behavior on UNFIXED code for non-bug-condition inputs (also covered by existing 203-test suite)
  - Add explicit preservation assertions capturing observed behavior from the Preservation Requirements:
    - `stops_for_line("R_TRAM")` -> `["STA","STB","STC"]`; `stops_for_line("R_BUS")` -> `["STB","STD"]`
    - unknown route -> `[]`
    - mock repo delegates to `MockDataProvider.stops_for_line`
    - `route_shape("R_TRAM")` polyline unchanged
    - a multi-trip route yields representative-first then first-appearance order, de-duplicated
  - Run tests on UNFIXED code
  - **EXPECTED OUTCOME**: Tests PASS (this confirms baseline behavior to preserve)
  - Mark task complete when tests are written, run, and passing on unfixed code
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 3. Fix for stops_for_line O(trips × rows) full-table scan

  - [ ] 3.1 Build the load-time per-trip ordered stop index
    - In `_build_indexes`, add `self._stop_ids_by_trip: dict[str, list[str]]`
    - Populate via a single sort + groupby on `stop_times`: sort by `["trip_id","stop_sequence"]`, group by `trip_id`, collect ordered `stop_id`s as `str`
    - Guard the empty-`stop_times` case (empty dict), mirroring the `_rep_trip` guard
    - No new dependencies
    - _Bug_Condition: isBugCondition(repo, route_id) from design_
    - _Requirements: 2.1, 2.2_

  - [ ] 3.2 Rewrite stops_for_line to use the index
    - Replace `st[st["trip_id"] == trip_id].sort_values("stop_sequence")` with `self._stop_ids_by_trip.get(trip_id, [])`
    - Preserve the seed-from-representative-then-first-appearance de-duplication loop exactly
    - Keep the final projection through `_stops_by_id` unchanged
    - Leave mock delegation, unknown-route empty return, and `route_shape` untouched
    - _Expected_Behavior: expectedBehavior(result) from design (Property 1)_
    - _Preservation: Preservation Requirements from design (Property 2)_
    - _Requirements: 2.1, 2.2, 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 3.3 Verify bug condition exploration test now passes
    - **Property 1: Expected Behavior** - Precomputed Per-Trip Lookups (No Full-Table Scans)
    - **IMPORTANT**: Re-run the SAME test from task 1 - do NOT write a new test
    - Run bug condition exploration test from step 1
    - **EXPECTED OUTCOME**: Test PASSES (scan count 0 - confirms bug is fixed)
    - _Requirements: 2.1, 2.2_

  - [ ] 3.4 Verify preservation tests still pass
    - **Property 2: Preservation** - Identical Stops, Order, Scoping, and Mock Path
    - **IMPORTANT**: Re-run the SAME tests from task 2 - do NOT write new tests
    - Run preservation tests from step 2
    - **EXPECTED OUTCOME**: Tests PASS (confirms no regressions)
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 4. Checkpoint - Ensure all tests pass
  - Run the full backend pytest suite; all previously-passing tests (203) plus the new tests must pass
  - Confirm no public API or response-shape changes
  - Clean up any temporary files
  - Ensure all tests pass, ask the user if questions arise
