# Design Document

## Overview

The Budapest Public Transport Delay Monitor is a two-tier web application:

- A **Python backend** that ingests BKK GTFS (static) and GTFS-Realtime (live) feeds, processes them with pandas, computes delays and a "problem score" per route, serves current weather from Open-Meteo, trains/serves a scikit-learn travel-time model, and exposes everything over a JSON REST API.
- A **React + Tailwind CSS frontend** that renders the dashboard described in the wireframe: a map of local lines, a local-lines list, a Top-5 problematic-routes list, a route selector (line to stop), a two-column departures/predictions panel, a vertical arrival timeline, a global data-status indicator, and a current weather widget.

The system uses only free data sources. Every live data source has a mock-data fallback, and a global status flag (green = live, orange = mock) is propagated to the UI. Predictions are weather-adjusted but never weather-dependent: if weather is missing, the model still returns a prediction using imputed weather features.

### Design Goals

- **Resilience first.** Any single feed failure degrades gracefully to mock data without crashing or blocking the UI (R1.3, R9.3, R10).
- **Free-only.** No paid APIs; Open-Meteo needs no key; map tiles come from OpenStreetMap (Stack & Constraints).
- **Prediction always available.** Weather is an optional, imputable feature (R5.5, R6.4).
- **Fast reads.** GTFS static data is loaded once and cached in memory as pandas DataFrames; GTFS-RT is polled on an interval and cached (R9.1, R9.2).

### Requirements Mapping (summary)

| Requirement | Primary components |
|---|---|
| R1 Real-time delay dashboard | RealtimeService, DelayComputer, /api/delays, Dashboard, DataStatusBadge |
| R2 Local lines map | GtfsRepository, /api/lines, /api/stops, TransitMap, LocalLinesList |
| R3 Top 5 problematic routes | DelayComputer.problem_scores, /api/problematic-routes, ProblematicRoutesList |
| R4 Route selection | /api/lines, /api/lines/{id}/stops, RouteSelector |
| R5 Departures + prediction view | DepartureService, PredictionService, /api/departures, /api/predict, DeparturesPanel, PredictionPanel |
| R6 Prediction model | TravelTimeModel, FeatureBuilder, WeatherService |
| R7 Vertical arrival timeline | PredictionService.timeline, /api/timeline, ArrivalTimeline |
| R8 Weather widget | WeatherService, /api/weather, WeatherWidget |
| R9 Ingestion pipeline | GtfsLoader, GtfsRepository, RealtimeService, MockDataProvider |
| R10 Data status and resilience | DataStatus flag on every response, DataStatusBadge, frontend error states |

## Architecture

### High-level diagram

```
                         +--------------------------------------------+
                         |                Frontend                    |
                         |        React + Tailwind + Leaflet          |
                         |                                            |
                         |  Dashboard                                 |
                         |  - DataStatusBadge    - WeatherWidget      |
                         |  - TransitMap         - RouteSelector      |
                         |  - LocalLinesList     - DeparturesPanel    |
                         |  - ProblematicRoutes  - PredictionPanel    |
                         |  - ArrivalTimeline                         |
                         +-------------------+------------------------+
                                             | JSON REST (HTTP)
                         +-------------------v------------------------+
                         |            Backend (FastAPI)               |
                         |                                            |
                         |  API layer (routers)                       |
                         |  - DelayComputer      - PredictionService  |
                         |  - DepartureService   - WeatherService     |
                         |  - Ranking (problem scores)                |
                         |                                            |
                         |  Data layer                                |
                         |  - GtfsRepository (static, pandas cache)   |
                         |  - RealtimeService (GTFS-RT poller+cache)  |
                         |  - MockDataProvider (fallback)             |
                         |  - TravelTimeModel (scikit-learn)          |
                         +-----+---------------+-------------+--------+
                               |               |             |
                    BKK GTFS static      BKK GTFS-RT     Open-Meteo
                    (zip: routes,        (protobuf:      (current
                    trips, stops,        trip updates,   weather,
                    stop_times)          vehicle pos)    no key)
```

### Backend framework choice

**FastAPI** is chosen over Flask because:
- Native async support for concurrent feed polling and outbound HTTP (Open-Meteo, GTFS-RT).
- Automatic OpenAPI/JSON schema docs, satisfying R9.4 ("documented JSON REST endpoints").
- Pydantic models give typed, validated request/response contracts shared conceptually with the frontend.

Served with uvicorn. pandas, scikit-learn, joblib, requests/httpx, and gtfs-realtime-bindings (protobuf) are the core dependencies.

### Runtime data flow

1. **Startup:** GtfsLoader reads the BKK GTFS zip and loads routes, trips, stops, stop_times, calendar into pandas DataFrames held by GtfsRepository (R9.1).
2. **Background poller:** RealtimeService polls GTFS-RT on an interval (e.g., 30s), parses trip updates, and stores the latest snapshot plus a fetched_at timestamp. On failure it flips to mock mode (R9.2, R9.3).
3. **Request time:** API routers read cached static + realtime data, compute derived values (delays, rankings, departures, predictions), and return JSON with an attached data_status.
4. **Weather:** WeatherService fetches Open-Meteo current weather with a short TTL cache; failures produce a null/degraded weather payload but never block other endpoints.

## Data Sources and Formats

### BKK GTFS (static)

Standard GTFS zip. Relevant files/columns:
- routes.txt: route_id, route_short_name, route_type (mode), route_color.
- trips.txt: trip_id, route_id, service_id, direction_id, shape_id.
- stops.txt: stop_id, stop_name, stop_lat, stop_lon.
- stop_times.txt: trip_id, stop_id, arrival_time, departure_time, stop_sequence.

**Mode mapping** (GTFS route_type to UI color, R2.2):

| route_type | mode | color |
|---|---|---|
| 3 | bus | light blue |
| 0 | tram | yellow |
| 11 (or bus subtype used by BKK for trolley) | trolleybus | red |
| 1 | metro | official metro line color from route_color |

> Note: BKK's exact route_type codes for trolleybus will be confirmed against the live feed during implementation; the mapping is centralized in one module so it can be adjusted in one place.

### BKK GTFS-Realtime

Protobuf feed parsed via gtfs-realtime-bindings. We consume **TripUpdates** (per-stop arrival/departure delays) and optionally **VehiclePositions** (for map vehicle dots, if time permits). Delay is read from stop_time_update.arrival.delay (seconds).

### Open-Meteo

Free, no API key. Current-weather endpoint returns temperature, weather code, wind, precipitation. Used both for the R8 widget and as model features. Weather codes are mapped to human-readable summaries in a small lookup.

## Components and Interfaces

### Backend components

#### GtfsLoader
Reads the GTFS zip into DataFrames. Pure I/O + parsing.
```python
class GtfsLoader:
    def load(self, zip_path: str) -> GtfsTables: ...
# GtfsTables: dataclass holding routes, trips, stops, stop_times, calendar DataFrames
```

#### GtfsRepository
In-memory query layer over the static tables. Cached at startup.
```python
class GtfsRepository:
    def list_lines(self) -> list[Line]: ...
    def stops_for_line(self, route_id: str) -> list[Stop]: ...          # R4.2
    def stops_near(self, lat: float, lon: float, radius_m: int) -> list[Stop]: ...  # R2.1
    def route_shape(self, route_id: str) -> list[LatLon]: ...           # R2.4 highlight
    def scheduled_stop_times(self, trip_id: str) -> pd.DataFrame: ...
    def mode_of(self, route_id: str) -> Mode: ...                       # R2.2 color
```

#### RealtimeService
Background poller + cache for GTFS-RT. Owns the realtime DataStatus.
```python
class RealtimeService:
    def start(self) -> None: ...          # launches background polling task
    def latest_trip_updates(self) -> RealtimeSnapshot: ...
    @property
    def status(self) -> DataStatus: ...   # LIVE if fresh, MOCK if failed/stale (R1.2/1.3, R9.3)
```
Staleness threshold (e.g., snapshot older than 2 polling intervals) flips status to MOCK.

#### MockDataProvider
Deterministic mock delays/departures used whenever a live source is unavailable, so the UI always has content (R1.3, R9.3, R10.3).

#### DelayComputer
Joins realtime trip updates against the static schedule to produce per-route delays and problem scores.
```python
class DelayComputer:
    def route_delays(self) -> list[RouteDelay]: ...      # R1.1, R1.4
    def problem_scores(self) -> list[ProblemScore]: ...  # R3.1
    def top_problematic(self, n: int = 5) -> list[ProblemScore]: ...  # R3.2
```
**Problem score** (R3.1): a weighted blend of mean delay, share of trips delayed beyond a threshold, and max delay on the route, normalized so routes are comparable across modes. Exact weights configurable; documented in code.

#### DepartureService
Builds upcoming departures for a selected stop, merging scheduled times with realtime delay.
```python
class DepartureService:
    def upcoming(self, route_id: str, stop_id: str, limit: int = 10) -> list[Departure]: ...  # R5.2
```

#### WeatherService
Open-Meteo client with TTL cache and graceful failure.
```python
class WeatherService:
    def current(self, lat: float, lon: float) -> Weather | None: ...  # None on failure (R8.3, R6.4)
```

#### TravelTimeModel + FeatureBuilder
scikit-learn regressor predicting expected travel time between stops.
```python
class FeatureBuilder:
    def build(self, route_id: str, stop_id: str,
              weather: Weather | None,
              realtime: RealtimeSnapshot) -> pd.DataFrame: ...

class TravelTimeModel:
    def train(self, X: pd.DataFrame, y: pd.Series) -> None: ...
    def predict(self, X: pd.DataFrame) -> float: ...
    def save(self, path: str) -> None: ...
    def load(self, path: str) -> None: ...
```
- Model: sklearn.ensemble.HistGradientBoostingRegressor (handles missing values natively) or a Pipeline with SimpleImputer + RandomForestRegressor. Choosing an imputation-friendly setup directly supports R6.4 (weather optional).
- Persisted with joblib to data/delay_model.joblib.
- **Features:** scheduled segment duration, hour-of-day, day-of-week, route mode, recent observed delay on the route, and weather features (temperature, precipitation, wind, weather-code category). Weather features are imputed when missing.
- **Target:** actual observed travel time between consecutive stops, derived from historical GTFS-RT vs. schedule (collected during a data-gathering phase, or approximated with a synthetic training set for the initial deliverable, documented in tasks).

#### PredictionService
Orchestrates weather + features + model for the R5 prediction column and R7 timeline.
```python
class PredictionService:
    def predict_travel_time(self, route_id: str, stop_id: str) -> Prediction: ...  # R5.3, R5.4
    def arrival_timeline(self, route_id: str, stop_id: str) -> list[TimelineNode]: ...  # R7
```
predict_travel_time fetches weather (may be None), builds features, calls the model, and returns the expected time plus the current-vs-scheduled adjustment. It **never** raises on missing weather (R5.5, R6.4); it only reports "prediction unavailable" if the transit inputs themselves cannot be built (R5.6).

### API layer (endpoints)

All responses include a shared data_status object (R10.1). All are GET unless noted.

| Endpoint | Purpose | Requirements |
|---|---|---|
| GET /api/status | Global data status (live/mock per source) | R10.1, R10.2 |
| GET /api/weather?lat&lon | Current temp + condition summary | R8 |
| GET /api/lines | All lines (id, short name, mode, color) | R2.3, R4.1 |
| GET /api/lines/{route_id}/stops | Stops for a specific line only | R4.2, R4.3 |
| GET /api/lines/{route_id}/shape | Polyline for map highlight | R2.4 |
| GET /api/stops/near?lat&lon&radius | Nearby stops for the map | R2.1 |
| GET /api/delays | Current per-route delays | R1.1, R1.4 |
| GET /api/problematic-routes?limit=5 | Top-N problematic routes | R3 |
| GET /api/departures?route_id&stop_id | Upcoming departures for a stop | R5.1, R5.2 |
| GET /api/predict?route_id&stop_id | Weather/delay-adjusted prediction | R5.3-5.6, R6 |
| GET /api/timeline?route_id&stop_id | Vertical arrival timeline nodes | R7 |

**Shared response envelope:**
```json
{
  "data": { "...": "..." },
  "data_status": { "source": "realtime|mock", "fetched_at": "ISO-8601", "stale": false }
}
```

### Frontend components (React + Tailwind)

Component tree mirrors the wireframe:

```
Dashboard
- Header
  - DataStatusBadge      // top-left: green=live, orange=mock (R10.1)
  - WeatherWidget        // top-right: temp + condition (R8)
- LeftColumn "Local lines info"
  - TransitMap           // Leaflet + OSM tiles, color-coded stops/lines (R2.1, R2.2)
  - LocalLinesList       // click -> highlight on map (R2.3, R2.4)
  - ProblematicRoutesList// Top 5 (R3)
- RightColumn "Choose a route"
  - RouteSelector
    - LineSearchBar      // search/select line (R4.1)
    - StopSearchBar      // scoped to selected line (R4.2, R4.3, R4.5 disabled until line chosen)
  - TwoColumnPanel
    - DeparturesPanel    // departures column (R5.1, R5.2)
    - PredictionPanel    // prediction column, weather-adjusted (R5.3-5.6)
  - ArrivalTimeline      // vertical timeline (R7)
```

**State management:** lightweight, React Query (or SWR) for server state with polling intervals (satisfies R1.5 auto-refresh); local component state for selection (selectedLine, selectedStop). Selecting a line resets the stop and drives both the map highlight and the departures/prediction/timeline fetches.

**Map:** Leaflet with OpenStreetMap tiles (free). A shared color map module encodes the mode-to-color rules so map, lists, and legend stay consistent (R2.2). Clicking a line in LocalLinesList sets highlightedLine, which the map uses to draw the route shape (/api/lines/{id}/shape) and emphasize its stops (R2.4).

**Data status:** DataStatusBadge reads /api/status (and/or the envelope on each response). If the backend is unreachable, components render an error/degraded state instead of blank content (R10.3).

## Data Models

Backend Pydantic models (frontend consumes the JSON equivalents):

```python
class DataStatus(BaseModel):
    source: Literal["realtime", "mock"]
    fetched_at: datetime
    stale: bool

class Mode(str, Enum):
    BUS = "bus"; TRAM = "tram"; TROLLEYBUS = "trolleybus"; METRO = "metro"

class Line(BaseModel):
    route_id: str
    short_name: str
    mode: Mode
    color: str          # hex; metro uses official route_color

class Stop(BaseModel):
    stop_id: str
    name: str
    lat: float
    lon: float

class RouteDelay(BaseModel):
    route_id: str
    short_name: str
    mode: Mode
    avg_delay_min: float
    max_delay_min: float

class ProblemScore(BaseModel):
    route_id: str
    short_name: str
    mode: Mode
    score: float
    avg_delay_min: float

class Departure(BaseModel):
    trip_id: str
    scheduled: datetime
    delay_min: float
    expected: datetime

class Weather(BaseModel):
    temperature_c: float
    condition: str      # human-readable summary
    weather_code: int
    wind_kph: float
    precipitation_mm: float

class Prediction(BaseModel):
    expected_travel_min: float
    scheduled_travel_min: float
    adjustment_min: float          # expected - scheduled
    weather_used: bool             # false when weather was missing (R5.5)
    available: bool                # false only when transit inputs missing (R5.6)

class TimelineNode(BaseModel):
    stop_id: str
    name: str
    stop_sequence: int
    expected_arrival: datetime
    is_current: bool
```

## Error Handling

Design principle: **degrade, do not fail.** Each external dependency has an isolated failure mode.

| Failure | Behavior | Requirement |
|---|---|---|
| GTFS static zip missing/corrupt at startup | Log error; attempt cached copy in data/; if none, load minimal mock catalog and mark status mock | R9.3, R10 |
| GTFS-RT poll fails or snapshot stale | RealtimeService.status = MOCK; MockDataProvider supplies delays; badge turns orange | R1.3, R9.3, R10.2 |
| Open-Meteo fails | WeatherService.current returns None; widget shows fallback; predictions proceed with imputed weather (weather_used=false) | R8.3, R5.5, R6.4 |
| Prediction transit inputs unbuildable | Prediction.available=false; PredictionPanel shows "prediction unavailable" | R5.6 |
| Backend unreachable from frontend | Components render error/degraded state, not blank | R10.3 |
| Geolocation denied/unavailable | Map centers on Budapest default coordinates | R2.5 |

Backend endpoints return HTTP 200 with a degraded payload where a partial answer is meaningful (e.g., weather null), reserving non-200 for true server errors. All external calls are wrapped with timeouts and try/except that log and fall back.

## Testing Strategy

- **Unit tests (pytest):**
  - DelayComputer: delay math and problem-score ranking on fixture DataFrames (R1.4, R3.1, R3.2, R3.5).
  - GtfsRepository: line listing, stops-for-line scoping, nearby-stop queries, mode/color mapping (R2.2, R4.2).
  - FeatureBuilder / TravelTimeModel: prediction returns a value with weather present AND with weather None (R5.5, R6.4).
  - WeatherService: success parse and failure to None (R8.3).
  - RealtimeService: status flips to MOCK on failure/staleness (R1.3, R9.3).
- **API tests:** FastAPI TestClient asserts each endpoint's shape, the data_status envelope, and mock fallback paths (R9.4, R10.1).
- **Frontend tests:** React Testing Library for RouteSelector (stop bar disabled until line chosen, scoped to line, R4.2/4.5), PredictionPanel (renders prediction when weather_used=false, R5.5), DataStatusBadge (green/orange states, R10.1).
- **Manual/integration:** run against the live BKK + Open-Meteo feeds once to confirm real data renders and the badge shows green; then simulate outage to confirm orange/mock path.

## Correctness Properties

These invariants the implementation must uphold; each is verified by the tests in the Testing Strategy.

### Property 1: Prediction availability is independent of weather
For any selectable (route_id, stop_id) with valid transit inputs, `/api/predict` returns `available=true` regardless of whether Open-Meteo succeeded. Missing weather only sets `weather_used=false`, never `available=false`.

**Validates: Requirements 5.5, 6.4**

### Property 2: Stop scoping
`/api/lines/{route_id}/stops` returns only stops that belong to that route_id; no stop from another line appears.

**Validates: Requirements 4.2, 4.3**

### Property 3: Top-5 ordering and size
`/api/problematic-routes` returns at most 5 routes, sorted by descending problem score, and only routes with a measurable delay.

**Validates: Requirements 3.2, 3.5**

### Property 4: Data-status truthfulness
Every response envelope's `data_status.source` reflects the actual source used to build that payload: `realtime` only when a fresh live snapshot was used, otherwise `mock`.

**Validates: Requirements 1.2, 1.3, 10.1, 10.2**

### Property 5: Timeline head invariant
The first `TimelineNode` returned by `/api/timeline` has `is_current=true` and corresponds to the selected stop; subsequent nodes follow in increasing `stop_sequence`.

**Validates: Requirements 7.1, 7.2**

### Property 6: No paid calls
All outbound network calls target only BKK GTFS/GTFS-RT and Open-Meteo endpoints; no code path contacts a paid API.

**Validates: Requirements 9.5**

### Property 7: Non-crashing degradation
A failure in any single external source (static zip, GTFS-RT, Open-Meteo) leaves all other endpoints responsive with either live or mock data.

**Validates: Requirements 9.3, 10.3**

### Property 8: Mode-color consistency
A given route's mode maps to exactly one color across the map, lists, and legend via the shared color module.

**Validates: Requirements 2.2**

## Design Decisions and Rationale

1. **FastAPI over Flask:** async polling + outbound HTTP and free OpenAPI docs (R9.4).
2. **In-memory pandas cache for static GTFS:** the static feed is large but changes rarely; loading once at startup keeps request latency low (R9.1).
3. **Weather as an optional, imputable feature:** using an imputation-friendly model (HistGradientBoosting or SimpleImputer pipeline) is what makes "weather-adjusted but not weather-dependent" true at the model level, directly satisfying R5.5/R6.4 rather than patching it in the API.
4. **Shared data_status envelope on every response:** makes R10 uniform and lets the badge reflect per-source state without special-casing endpoints.
5. **Leaflet + OpenStreetMap:** satisfies the no-paid-APIs constraint for mapping while giving full control over per-mode styling (R2.2).
6. **Centralized mode-to-color map:** one source of truth shared by map, lists, and legend prevents drift in the color coding.
7. **React Query polling:** satisfies periodic refresh (R1.5, R3.4) without manual reload logic.
