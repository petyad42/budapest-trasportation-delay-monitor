# Implementation Plan

## Overview

This plan implements the Budapest Public Transport Delay Monitor in dependency order: backend data foundation first (models, static GTFS, repository), then realtime ingestion, delay/ranking logic, weather and the scikit-learn prediction model, the REST API, and finally the React + Tailwind frontend and end-to-end verification. Each task is a discrete, testable coding step that references the requirements it satisfies. Every backend feature ships with unit or API tests, and each external dependency is exercised in both its live and mock/fallback paths.

## Task Dependency Graph

```
1 (scaffold)
+-- 2 (models)
    +-- 3 (GtfsLoader)
    |   +-- 4 (GtfsRepository)
    +-- 5 (MockDataProvider)
    +-- 6 (RealtimeService) ......... needs 5
        +-- 7 (DelayComputer) ....... needs 4, 6
        +-- 8 (WeatherService)
        +-- 11 (DepartureService) ... needs 4, 6
        +-- 9 (FeatureBuilder + TravelTimeModel) ... needs 8
            +-- 10 (training script + artifact)
            +-- 12 (PredictionService) ... needs 4, 8, 9, 11
                +-- 13 (REST API) ........ needs 4, 7, 8, 11, 12

Frontend (needs 13 available):
14 (scaffold)
+-- 15 (header: DataStatusBadge, WeatherWidget)
+-- 16 (TransitMap)
|   +-- 17 (LocalLinesList + highlight)
+-- 18 (ProblematicRoutesList)
+-- 19 (RouteSelector)
    +-- 20 (Departures + Prediction panels)
    +-- 21 (ArrivalTimeline)
        +-- 22 (Dashboard assembly + polling) ... needs 15-21

23 (end-to-end verification) ... needs 13, 22
```

```json
{
  "waves": [
    { "wave": 1, "tasks": [1] },
    { "wave": 2, "tasks": [2] },
    { "wave": 3, "tasks": [3, 5, 8] },
    { "wave": 4, "tasks": [4, 6] },
    { "wave": 5, "tasks": [7, 11, 9] },
    { "wave": 6, "tasks": [10, 12] },
    { "wave": 7, "tasks": [13] },
    { "wave": 8, "tasks": [14] },
    { "wave": 9, "tasks": [15, 16, 18, 19] },
    { "wave": 10, "tasks": [17, 20, 21] },
    { "wave": 11, "tasks": [22] },
    { "wave": 12, "tasks": [23] }
  ]
}
```

## Tasks

## Backend: foundation and data ingestion

- [x] 1. Set up backend project scaffold and dependencies
  - Create the `backend/` package with `__init__.py`, `config.py`, and a FastAPI `main.py` entrypoint.
  - Add `requirements.txt` with fastapi, uvicorn, pandas, scikit-learn, joblib, httpx, gtfs-realtime-bindings, protobuf, pytest.
  - Add `config.py` reading feed URLs, poll interval, staleness threshold, and Budapest default coordinates from environment with sane defaults; add `.env.example`.
  - _Requirements: 9.4, 9.5_

- [x] 2. Define shared data models
  - Implement the Pydantic models from the design: DataStatus, Mode, Line, Stop, RouteDelay, ProblemScore, Departure, Weather, Prediction, TimelineNode.
  - Implement the shared response envelope helper that wraps `data` with a `data_status` object.
  - _Requirements: 10.1_

- [x] 3. Implement GtfsLoader for static GTFS parsing
  - Read the GTFS zip into pandas DataFrames for routes, trips, stops, stop_times, calendar.
  - Return a GtfsTables dataclass; handle missing/corrupt zip by raising a typed error the repository can catch.
  - Write unit tests loading a small fixture GTFS zip.
  - _Requirements: 9.1_

- [x] 4. Implement GtfsRepository query layer with mode/color mapping
  - Implement list_lines, stops_for_line, stops_near (haversine radius), route_shape, scheduled_stop_times, mode_of.
  - Add a centralized mode-to-color module (bus=light blue, tram=yellow, trolleybus=red, metro=official route_color) and confirm BKK route_type codes.
  - Write unit tests for stops_for_line scoping and mode/color mapping.
  - _Requirements: 2.1, 2.2, 2.4, 4.2, 4.3_

## Backend: realtime, delays, and resilience

- [x] 5. Implement MockDataProvider
  - Generate deterministic mock delays, departures, and a mock line/stop catalog usable when any live source is unavailable.
  - _Requirements: 1.3, 9.3, 10.3_

- [x] 6. Implement RealtimeService with background polling and status
  - Poll GTFS-RT on the configured interval, parse TripUpdates via gtfs-realtime-bindings, cache the latest snapshot with fetched_at.
  - Expose a `status` property that returns LIVE when fresh and MOCK when the poll fails or the snapshot is stale.
  - Write unit tests asserting the status flips to MOCK on failure and on staleness.
  - _Requirements: 1.2, 1.3, 9.2, 9.3_

- [x] 7. Implement DelayComputer for per-route delays and problem scores
  - Join realtime trip updates against the static schedule to compute per-route avg/max delay in minutes.
  - Implement the weighted, normalized problem score and top_problematic(n=5).
  - Write unit tests for delay math and Top-5 ranking (including the fewer-than-5 case).
  - _Requirements: 1.1, 1.4, 3.1, 3.2, 3.5_

## Backend: weather, model, departures, predictions

- [x] 8. Implement WeatherService (Open-Meteo)
  - Fetch current weather (temperature, weather_code, wind, precipitation) with a TTL cache and timeout.
  - Map weather_code to a human-readable condition; return None on failure without raising.
  - Write unit tests for successful parse and failure-to-None.
  - _Requirements: 8.1, 8.2, 8.3, 6.1_

- [x] 9. Implement FeatureBuilder and TravelTimeModel (scikit-learn)
  - Build the feature frame: scheduled segment duration, hour-of-day, day-of-week, route mode, recent observed delay, and weather features; impute weather features when weather is None.
  - Implement TravelTimeModel with train/predict/save/load using an imputation-friendly regressor (HistGradientBoostingRegressor or SimpleImputer pipeline), persisted to data/delay_model.joblib.
  - Write unit tests asserting predict returns a value both with weather present and with weather None.
  - _Requirements: 6.2, 6.4, 5.5_

- [x] 10. Provide a training script and initial model artifact
  - Add a script that assembles a training set from GTFS-RT-vs-schedule history, with a documented synthetic-bootstrap fallback for the initial deliverable.
  - Train and save the model artifact; ensure only free data sources are used.
  - _Requirements: 6.5_

- [x] 11. Implement DepartureService
  - Build upcoming departures for a selected stop by merging scheduled times with realtime delay; return scheduled, delay, and expected times.
  - Write unit tests on fixture data.
  - _Requirements: 5.1, 5.2_

- [x] 12. Implement PredictionService (prediction + timeline)
  - Implement predict_travel_time: fetch weather (may be None), build features, call the model, return expected/scheduled/adjustment with weather_used and available flags. Never raise on missing weather; set available=false only when transit inputs are unbuildable.
  - Implement arrival_timeline: first node is the selected stop (is_current=true), followed by downstream stops in stop_sequence order with expected arrivals.
  - Write unit tests for the weather-missing path (available stays true) and the timeline head invariant.
  - _Requirements: 5.3, 5.4, 5.5, 5.6, 6.3, 7.1, 7.2, 7.3, 7.4_

## Backend: API layer

- [x] 13. Wire up REST endpoints with the data_status envelope
  - Implement routers for: /api/status, /api/weather, /api/lines, /api/lines/{route_id}/stops, /api/lines/{route_id}/shape, /api/stops/near, /api/delays, /api/problematic-routes, /api/departures, /api/predict, /api/timeline.
  - Attach the data_status envelope to every response; return degraded payloads (HTTP 200) where partial answers are meaningful.
  - Write FastAPI TestClient tests for each endpoint shape, the envelope, and mock fallback paths.
  - _Requirements: 1.5, 3.4, 9.4, 10.1, 10.2_

## Frontend: scaffold and shared infrastructure

- [x] 14. Scaffold the React + Tailwind frontend
  - Create the frontend project with React, Tailwind CSS, Leaflet, and React Query (or SWR).
  - Configure an API client pointing at the backend base URL and unwrapping the data_status envelope.
  - Add the shared mode-to-color module mirroring the backend colors.
  - _Requirements: 2.2_

- [x] 15. Implement DataStatusBadge and WeatherWidget (header)
  - DataStatusBadge reads status and shows green (realtime) / orange (mock); reflects source transitions.
  - WeatherWidget shows current temperature and condition, with a graceful fallback when weather is unavailable.
  - Write component tests for the green/orange states and the weather fallback.
  - _Requirements: 8.1, 8.2, 8.3, 10.1, 10.2, 10.3_

## Frontend: left column (local lines info)

- [x] 16. Implement TransitMap with geolocation and color-coded stops
  - Render a Leaflet map with OSM tiles centered on the user's location; fall back to Budapest default when geolocation is unavailable.
  - Plot nearby stops color-coded by mode.
  - _Requirements: 2.1, 2.2, 2.5_

- [x] 17. Implement LocalLinesList with map highlight
  - Render the list of local lines; on click, fetch the route shape and highlight the line's route and stops on the map.
  - _Requirements: 2.3, 2.4_

- [x] 18. Implement ProblematicRoutesList (Top 5)
  - Display the top 5 problematic routes with identifier, mode, and current delay metric; auto-refresh with polling.
  - _Requirements: 3.2, 3.3, 3.4, 3.5_

## Frontend: right column (choose a route)

- [x] 19. Implement RouteSelector (line and stop search)
  - LineSearchBar searches/selects from available lines.
  - StopSearchBar is disabled/empty until a line is chosen and filters to only the selected line's stops; selecting a line resets the stop.
  - Write component tests for the disabled-until-line and scoped-to-line behavior.
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

- [x] 20. Implement DeparturesPanel and PredictionPanel (two columns)
  - DeparturesPanel lists upcoming departures with scheduled time and delay.
  - PredictionPanel shows the weather/delay-adjusted expected travel time and the current-vs-scheduled adjustment; renders the prediction even when weather_used=false; shows "prediction unavailable" only when available=false.
  - Write a component test asserting the prediction renders when weather_used=false.
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

- [x] 21. Implement ArrivalTimeline
  - Render a vertical timeline whose first node is the selected (current) stop, followed by subsequent stops with expected arrivals; handle the no-downstream-stops case.
  - _Requirements: 7.1, 7.2, 7.3, 7.4_

- [x] 22. Assemble the Dashboard layout and periodic refresh
  - Compose the header, left column (map + local lines + Top 5), and right column (selector + two-column panel + timeline) per the wireframe.
  - Configure polling intervals so delays and rankings refresh without a full page reload; render error/degraded states when the backend is unreachable.
  - _Requirements: 1.5, 3.4, 10.3_

## Integration and verification

- [x] 23. End-to-end verification against live and simulated-outage modes
  - Run the full stack against live BKK + Open-Meteo feeds; confirm real data renders and the badge is green.
  - Simulate feed outages; confirm mock data renders, the badge turns orange, weather falls back, and predictions still display.
  - Confirm no code path calls a paid API.
  - _Requirements: 1.2, 1.3, 5.5, 8.3, 9.3, 9.5, 10.2, 10.3_

## Notes

- Tasks are ordered by dependency; complete backend data/model tasks before the API, and the API before the frontend consumes it.
- Requirements references map each task back to `requirements.md`; the correctness properties in `design.md` are validated by the tests called out in tasks 4, 6, 7, 8, 9, 12, 13, 19, 20, and 23.
- The prediction model must remain weather-adjusted but not weather-dependent (tasks 9 and 12): missing weather sets `weather_used=false` but never blocks a prediction.
- Task 10's training target depends on historical GTFS-RT data; use the documented synthetic-bootstrap fallback if insufficient history is available for the initial deliverable.
- Only free data sources (BKK GTFS, BKK GTFS-RT, Open-Meteo, OpenStreetMap tiles) may be used; task 23 explicitly verifies no paid API is called.
