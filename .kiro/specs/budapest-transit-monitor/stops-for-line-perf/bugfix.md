# Bugfix Requirements Document

## Introduction

`GtfsRepository.stops_for_line(route_id)` resolves a route's stops by looping over
every trip of the route and, for each trip, performing a full linear scan of the
entire `stop_times` DataFrame (`st[st["trip_id"] == trip_id]`). On the live BKK
static GTFS feed `stop_times` has ~4.3M rows and a real route (e.g. route `0050`)
has ~1030 trips, so the method is O(trips × rows) and takes ~2 minutes per route.

Because `GET /api/lines/{route_id}/stops`, `GET /api/departures`, `GET /api/predict`,
and `GET /api/timeline` all resolve a route's stops through `stops_for_line`, they
all hang (~128 seconds measured) for real routes against the live feed. The defect
is invisible to the existing 203-test suite and to mock mode because fixture/mock
routes have only a handful of trips and tiny `stop_times` tables, so the repeated
scans are effectively instant.

## Bug Analysis

### Current Behavior (Defect)

1.1 WHEN `stops_for_line(route_id)` is called for a route whose trips reference a large `stop_times` table THEN the system performs one full linear scan of the entire `stop_times` DataFrame per trip (O(trips × rows)), taking ~128 seconds for a real BKK route

1.2 WHEN any of `/api/lines/{route_id}/stops`, `/api/departures`, `/api/predict`, or `/api/timeline` is requested for a real route against the live static GTFS feed THEN the request hangs for ~2 minutes because it resolves the route's stops via the O(trips × rows) `stops_for_line` scan

### Expected Behavior (Correct)

2.1 WHEN `stops_for_line(route_id)` is called for a route whose trips reference a large `stop_times` table THEN the system SHALL resolve the route's stops in time proportional to the number of trips in that route (plus the stops on them), using precomputed per-trip lookups instead of repeated full-table scans, completing well within a small time budget

2.2 WHEN any of `/api/lines/{route_id}/stops`, `/api/departures`, `/api/predict`, or `/api/timeline` is requested for a real route against the live static GTFS feed THEN the request SHALL complete promptly, no longer inheriting the O(trips × rows) stop-resolution cost

### Unchanged Behavior (Regression Prevention)

3.1 WHEN `stops_for_line(route_id)` is called for a known route THEN the system SHALL CONTINUE TO return the same `list[Stop]` in the same order (the representative trip's `stop_sequence` order, then first appearance across the route's other trips), de-duplicated

3.2 WHEN `stops_for_line(route_id)` is called for an unknown route THEN the system SHALL CONTINUE TO return an empty list

3.3 WHEN a repository is backed by mock data (`is_mock` is True) THEN the system SHALL CONTINUE TO delegate `stops_for_line` to the `MockDataProvider`, unchanged

3.4 WHEN `route_shape(route_id)` (which is derived from `stops_for_line`) is called THEN the system SHALL CONTINUE TO return the same ordered `(lat, lon)` polyline as before

3.5 WHEN the public API endpoints are called THEN the system SHALL CONTINUE TO return the same response shapes and stop scoping (a line returns only its own stops) as before
