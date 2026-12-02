# Jegyzet Claude-nak — Budapest Transit Monitor projekt beszámolóhoz

> **Claude, ez egy nyers jegyzet.** A feladatod, hogy ebből egy **rövid, jól strukturált
> beszámolót** generálj a projekt menetéről. A beszámoló kövesse a lenti
> „Dokumentációs követelmények” szakaszt (azonosító + cím, beadó, 2–3 bekezdéses
> leírás, a megoldás alátámasztása, és legfőképpen az **érdekes tanulságok**).
> A technikai részletek (architektúra, fájlok) itt azért vannak leírva, hogy a
> beszámolóban hitelesen tudj hivatkozni rá, mi készült el — ne másold be
> egészében, hanem foglald össze.

---

## 1. Dokumentációs követelmények (ezt kell teljesítenie a beszámolónak)

A beszámoló tartalmazza:
- a feladat **azonosítóját és címét**,
- a **beadó nevét** (ha többen vannak, ki mit csinált),
- **rövid, 2–3 bekezdéses leírást** a megoldás körülményeiről: mi sikerült, hogyan,
- **magát a megoldást**: promptok, git repo, képek, stb. amik alátámasztják,
- **érdekes tanulságokat — ez a legfontosabb rész.**

### Kitöltendő mezők (a beadónak kell megadnia — Claude kérje be, vagy hagyjon helykitöltőt)
- Feladat azonosítója: W1
- Feladat címe: Budapest Public Transport Delay Monitor (javasolt)
- Beadó neve / csapat és munkamegosztás: Dobos Péter
- Git repo URL: `<KITÖLTENDŐ>`
- Képernyőképek helye / hivatkozása: `<KITÖLTENDŐ>`

---

## 2. Mi ez a projekt (egy mondatban)

Budapesti tömegközlekedési **késés-monitor**: ingyenes **GTFS** menetrend +
**GTFS-Realtime** késésadatok + **időjárás** (Open-Meteo) alapján élő késéseket mutat,
rangsorolja a problémás vonalakat, és menetidőt becsül egy scikit-learn modellel.
Fizetős API nélkül. Két részből áll, amelyek együtt futnak: egy **FastAPI backend**
és egy **React + TypeScript frontend**.

## 3. Architektúra és ami ténylegesen elkészült

**Backend (Python / FastAPI), `backend/`:**
- `main.py` — FastAPI app, CORS, `/health`, és egy háttérben futó GTFS-RT poller
  (lifespan hookban indul, hogy az import mellékhatásmentes maradjon).
- `api.py` — minden `/api/*` végpont egy közös **envelope**-ban ad vissza adatot:
  `{ data, data_status: { source, fetched_at, stale } }`. Végpontok: `/status`,
  `/weather`, `/lines`, `/lines/{id}/stops`, `/lines/{id}/shape`, `/stops/near`,
  `/delays`, `/problematic-routes`, `/departures`, `/predict`, `/timeline`.
- `realtime_service.py` — GTFS-RT TripUpdates protobuf letöltése/parse-olása háttér
  szálon; kulcsmegoldás: a BKK feed nem `delay` mezőt, hanem **abszolút előrejelzett
  időt** ad, ezért `resolve_delays_against_schedule` a statikus menetrendhez illeszti
  (`delay = predicted_time − scheduled_time`), illetve a drift ellen van route/stop
  szintű legközelebbi-illesztés fallback is.
- `departure_service.py` — a statikus menetrend + élő késések összefésülése:
  `expected = scheduled + delay`. **Budapest-lokális** service-day anchor (fontos
  időzóna-bugfix: UTC-vel minden idő eltolódott).
- `delay_computer.py` — per-vonal átlag/max késés és normalizált „problem score”
  (átlagkésés, késett megfigyelések aránya, max késés súlyozott keveréke).
- `prediction_service.py` — menetidő-becslés (ML modell + heurisztikus fallback) és
  a függőleges **arrival timeline**; az időjárás *opcionális* (hiánya sosem blokkol).
- `weather_service.py`, `features.py`, `travel_time_model.py`, `train_model.py`,
  `gtfs_loader.py`, `gtfs_repository.py`, `mock_data.py`, `models.py`, `colors.py`,
  `config.py` — támogató rétegek. Minden modulhoz tartozik `*_test.py`.
- Elv végig: **„degrade, do not fail”** — kulcs hiányában mock módban fut, minden
  válasz jelzi a valódi adatforrást (`data_status`).

**Frontend (React + TypeScript + Vite + Tailwind v4 + Leaflet + React Query),
`frontend/src/`:**
- `lib/api.ts` — API kliens, ami kibontja az envelope-ot `{ data, status }`-ra, és
  `ApiError`-t dob, hogy a UI degradált állapotot tudjon mutatni.
- `lib/types.ts` — a backend Pydantic modellek TS megfelelői.
- `components/Dashboard.tsx` — a központi elrendezés; itt él a lifted state
  (`selectedLine`, `selectedStop`, `selectedDeparture`, `selectedDestination`),
  reset-fegyelemmel (vonal/megálló váltáskor törlődik a kiválasztás).
- Panelek: `TransitMap`, `LocalLinesList`, `ProblematicRoutesList`, `RouteSelector`,
  `DestinationSelector`, `DeparturesPanel`, `PredictionPanel` (+ `NextRideBlock`,
  `JourneyEstimateBlock`, `ReliabilityBlock`), `ArrivalTimeline`, `WeatherWidget`,
  `DataStatusBadge`, `LanguageToggle`, `QuickGuide`, `ErrorBoundary`.
- Tesztek Vitesttel + React Testing Library-vel (jsdom).

**Adat:** `data/budapest_gtfs.zip`, `data/delay_model.joblib`.

## 4. Hogyan készült — a munka menete (a beadó saját tapasztalatai alapján)

1. **1.0 verzió — egyetlen promptból (csak a feladatleírás).** Hibák:
   - nem volt valódi real-time adat,
   - az interaktív funkciók nem az elvárás szerint működtek,
   - a UI/UX használható, de kényelmetlen és nehezen átlátható volt.
2. **2.0 verzió — strukturált, specifikáció-vezérelt újraépítés:**
   - Az 1.0 kódját végigolvastatta a modellel, hogy az alapfunkciókat ne kelljen
     újraírni.
   - **Drótvázat** készített online, ChatGPT-vel *csak ellenőriztette/finomíttatta*
     (a tervet a beadó maga csinálta, a GPT csak tanácsot adott).
   - Telepítette a **grill-me** skillt, és a Kiro CLI-ben vele generáltatott egy
     implementációs tervet. A grill-me: kérdéseket tesz fel, a tervet minden
     kérdéskörre szétágaztatja (lefedve a projekt egészét); amikor elfogytak a
     kérdések, a **to-spec** skill-lel specifikációt generáltatott.
   - A tervet átnézte és finomította → ezekből lettek a `.md` fájlok (lásd a
     `.kiro/specs/` és `.agents/tasks/` mappák: requirements/design/tasks, plan,
     review, verification).
   - A `.md` fájlokat + a drótvázat + az 1.0 verzió mappáját beadva legeneráltatta
     a 2.0-t.
   - **A real-time adat volt a legnagyobb gond:** elküldte a BKK GO menetrend-/
     valós idejű adatait, jelezte, hogy a programunk nem egyezik, majd **workflow-t**
     indított, ami addig fixelt, amíg a menetrend és a real-time adat egyezett a
     BKK GO adataival. Ezután a real-time adatok **1–2%-os hibán belül** pontosak
     lettek. (Ez a kódban is látszik: `resolve_delays_against_schedule`, a
     Budapest-lokális anchor időzóna-javítás és a route/stop fallback.)
   - Végül a **UI-t** igazította — ez volt a könnyebb rész.
3. **Munkamódszer:** szinte minden fixhez tartozott egy `.md` fájl, amiből a Kiro
   tudta, pontosan mit kell elvégezni (lásd a `.agents/tasks/` artefaktumokat:
   `plan.md`, `review.md`, `verification.md`, `prediction-panel-redesign-plan.md`).

## 5. A megoldást alátámasztó bizonyítékok (amire a beszámoló hivatkozhat)

- **Spec-artefaktumok:** `.kiro/specs/budapest-transit-monitor/`
  (`requirements.md`, `design.md`, `tasks.md`) — a grill-me/to-spec kimenete.
  További specek: `prediction-panel-redesign/`, `arrival-timeline-selection-update/`.
- **Terv/review/verifikáció:** `.agents/tasks/plan.md`, `review.md`
  (verdict: **APPROVED**), `verification.md`, `prediction-panel-redesign-plan.md`.
- **Verifikációs eredmények (a verification.md-ből):** frontend `npm run build`
  (tsc + vite) hiba nélkül; `npm run test` **82/82** zöld (13 fájl); `npm run lint`
  0 hiba. A backendhez modulonként `*_test.py` tesztek tartoznak.
- **Futtatás (README):** backend `uvicorn backend.main:app --reload` (:8000),
  frontend `npm run dev` (:5173), a `/api` proxy a backendre mutat.
- **Promptok/skillek/workflow:** grill-me (kérdezgetős terv), to-spec (specifikáció),
  és egy iteratív fix-workflow a real-time adat BKK GO-hoz igazítására.
- **Git repo / képernyőképek:** `<KITÖLTENDŐ a beadó által>`.

## 6. Érdekes tanulságok (a beszámoló legfontosabb része — ezt emeld ki)

- Egy olyan ágenses modellnél, mint a Kiro, **ne bízz a single-prompt megoldásban** —
  egy promptból „elsőre jó” komplex app nem jön ki.
- **Jobb előbb 10 percet a specifikáció megírásával tölteni**, mint ugyanazt a 10
  percet egy rossz implementáció generálásával, amit utána javítgatni kell. A
  spec-vezérelt (requirements → design → tasks) munka megtérült.
- **Ne fogadd el az AI megoldását azonnal** — nézd át és finomítsd (a drótvázat is a
  beadó tervezte, a GPT csak tanácsot adott).
- **Mindig kérj összefoglalót** arról, mit generált és milyen döntési/megoldási
  folyamat mentén — így követhető és auditálható marad a munka.
- A **valós idejű adat volt a legnehezebb**: a BKK feed abszolút előrejelzett időt
  ad `delay` helyett, és a trip_id-k verziónként driftelnek; ezt csak a statikus
  menetrendhez illesztéssel és iteratív, valódi BKK GO adathoz mért fixeléssel
  lehetett 1–2%-os hibán belülre hozni. A **időzóna** (Budapest-lokális vs. UTC
  service-day anchor) klasszikus, könnyen elnézett hibaforrás volt.
- A **„degrade, do not fail”** elv (mock fallback + `data_status` jelzés) végig
  kifizetődött: az app akkor is működik és őszintén jelzi az adatforrását, ha nincs
  API-kulcs vagy elérhetetlen a feed.
- A **fixenkénti `.md` leírás** (plan/review/verification) jó munkafolyamatnak
  bizonyult: a modell pontos, írásos feladatleírásból dolgozott, és a review/
  verifikáció lépés fogta meg, hogy tényleg kész-e.

---

### Megjegyzés Claude-nak a formátumról
Tartsd a beszámolót tömörnek (kb. 1–1,5 oldal). Sorrend: cím + azonosító →
beadó/munkamegosztás → 2–3 bekezdéses leírás (1.0 → 2.0 → real-time küzdelem →
UI) → a megoldás alátámasztása (repo, specek, tesztek, képek) → **tanulságok**
(ezt bővebben). A `<KITÖLTENDŐ>` mezőket vagy kérd be, vagy hagyd meg
helykitöltőként.
