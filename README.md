<div align="center">

# Shakdan · Shaked Engine

**Parcel-level screening for Israel's "Shaked Alternative" urban-renewal law, delivered to developers as auditable dossiers.**

[**Live site: gng139.online**](https://gng139.online) · [Architecture](#architecture) · [Run locally](#run-locally) · [Engineering highlights](#engineering-highlights)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostgreSQL-PostGIS-4169E1?logo=postgresql&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

<img src="docs/media/landing.jpg" alt="Shakdan landing page: aerial view of Herzliya" width="860">

</div>

> The product UI is in Hebrew and right-to-left, because its users are Israeli real-estate
> developers. Code, commits and documentation are in English.

## The problem

Israel's **Amendment 139** to the Planning and Building Law (§70A–§70B, the *Shaked
Alternative*): a fast track that lets an old residential building be demolished and rebuilt at
up to **400% of its existing built area**. Whether a given parcel qualifies depends on a long
chain of conditions: zoning, plot size, building age, number of apartments, street width,
whether it was already renewed, and more. The facts live in municipal GIS layers, planning
PDFs and a scanned-permit archive. A developer who wants to know *"which plots in Herzliya are
worth pursuing?"* would otherwise research them one by one.

## What it does

A developer **draws an area on the map**, sets optional conditions and preferences, and gets up
to three **opportunity dossiers**. Each dossier contains:

- the **§70A threshold chain**: every gate passed, failed or unverified, with a cited source;
- **evidence for every field**: value, source URL, retrieval time and certainty level;
- a **feasibility scenario** ("Report 0"): revenue, costs and developer profit against a 16%
  minimum, calibrated on real developer reports;
- the **betterment levy** ceiling and estimate, comparable sales and a **unit-mix** optimizer;
- the **open gaps**: what is still unknown, stated explicitly instead of guessed.

Dossiers export to **PDF** and to an **Excel workbook with live formulas**, so the developer can
change an assumption and watch the margin move.

## Demo

[**▶ Watch the demo video**](https://drive.google.com/file/d/1YJmmpn_nqqtTM_eFs3_SK3lcWmJMTiLO/view?usp=sharing):
a walkthrough of the product.

## Try it live

**Live beta: <https://gng139.online>**

The beta runs on a free hosting plan, so the first page load can take up to a minute while
the server wakes up. If the page does not respond, wait and refresh.

The product walkthrough is a four-step flow: sign in, draw a rectangle on the map over the demo
area in Herzliya and run a scan, open one of the returned dossiers, then download it as **PDF**
and as **Excel**. In the workbook, change the sale price in the blue cell and the profit
recalculates, because the cells are live formulas. Signing up is open at `/signup`, but dossiers
are paid for with credits that an admin grants, so the demo video above is the quickest way to
see the full flow. The detailed demo script (Hebrew) is in
[`apps/shaked-engine/DEMO.md`](apps/shaked-engine/DEMO.md).

## Architecture

```mermaid
flowchart TB
    User(["Developer<br/>(browser, Hebrew RTL)"])

    subgraph Web["Render: shaked-web"]
        UI["Next.js 15 + Mantine<br/>react-leaflet map<br/>proxies /api/* to the API"]
    end

    subgraph ApiSvc["Render: shaked-api (Docker)"]
        API["FastAPI<br/>JWT auth, per-company tenancy,<br/>per-account rate limits"]
        Rules["City rules: Herzliya<br/>§70A gate chain, floors,<br/>policy-allowed area"]
        Econ["Economic service<br/>Report 0, betterment levy,<br/>unit-mix optimizer"]
        Export["Exports<br/>PDF + Excel with live formulas"]
        Worker["Dossier worker<br/>OCR + structured extraction"]
    end

    DB[("Neon: PostgreSQL + PostGIS<br/>parcels, field evidence,<br/>deliveries, task_queue")]

    subgraph Ext["Public data sources"]
        Archive["Municipal building archive<br/>one file at a time, on request"]
        Market["GovMap<br/>comparable sales"]
        GIS["Municipal + national GIS layers<br/>(ArcGIS, WFS)"]
    end

    User --> UI
    UI --> API
    API --> Rules
    API --> Econ
    API --> Export
    Rules --> DB
    Econ --> DB
    API -- "enqueue job" --> DB
    Worker -- "claim job<br/>FOR UPDATE SKIP LOCKED" --> DB
    Worker --> Econ
    Worker --> Archive
    Worker --> Market
    GIS -. "seeded once, offline" .-> DB
```

**How a request flows.** The browser only ever talks to one origin: Next.js proxies `/api/*` to
FastAPI, so there is no CORS surface to manage in production. A scan request validates the
polygon (inside the city boundary, at most 250 dunam), runs the gate chain over parcels stored
in PostGIS, and returns only **counts** to the customer. On acceptance, ready parcels are
delivered immediately and the rest are queued; the worker fetches the permit from the
municipal archive, extracts the building facts, pulls comparable sales and computes the
scenario, with every value written to the evidence table.

### Design decisions worth knowing

| Decision | Why |
|---|---|
| **Postgres as the job queue** (`SELECT … FOR UPDATE SKIP LOCKED`) | One fewer moving part than Redis or RabbitMQ; jobs and data commit in the same transaction; any number of workers can poll safely. Fits a free-tier deployment where the worker even runs inside the API process. |
| **Evidence-first data model** | Every value is an *observation* with a source, a timestamp and a certainty level. Only official, derived or manually verified values may decide a gate; OCR, AI and estimates are shown but never decide. |
| **City rules behind an interface** (`app/cities/base.py`) | Herzliya is implemented; Tel Aviv-Yafo is a documented stub. Adding a city means implementing one class, not touching the engine. |
| **Seeded GIS layers, live archive fetches** | National and municipal layers are loaded once into PostGIS (works offline, reproducible in CI). The building archive is fetched per customer request, never swept. |
| **PostGIS in the Israeli grid (EPSG:2039)** | Areas and distances are computed in metres on the grid the source data uses, and converted to WGS84 only for the map. |

## Engineering highlights

- **Freshness is enforced, not hoped for.** A field fetched more than 30 days ago stops
  deciding gates, and `stale_fields()` lists what expired, so stale data cannot silently produce
  a verdict.
- **Screen = PDF = Excel.** `scripts/check_surfaces.py` renders all three outputs for every
  parcel and fails if a number differs between them.
- **Mutation testing.** `tests/mutations.py` deliberately breaks key business rules and
  verifies that the test suite goes red, which checks that the tests actually guard the rules.
- **CI asks "is there a product?", not only "do tests pass".** After the unit tests, CI seeds
  all 699 Herzliya parcels and queries the resulting database to confirm enough parcels are
  screenable and at least one is deliverable. This was added after a seeding bug emptied the
  customer's result list while every test stayed green.
- **Honest uncertainty.** The calculator knows which half of the betterment levy is data (the
  rate under Amendment 139) and which half is a valuation, and a scenario resting on a missing
  input is marked **not deliverable** instead of showing a guessed profit.
- **Responsible data collection.** [`DATA_LAW.md`](POC/layer_a/data/DATA_LAW.md) defines what
  may be collected and stored: facts yes; permit drawings deleted after extraction; applicant
  names never read; **the municipal archive is never swept**, with a slow shared request pace
  and a hard stop at any CAPTCHA.
- **Per-account abuse protection.** Login and email limits are keyed by account rather than IP,
  because behind a proxy that forwards client-supplied headers a per-IP limit is both easy to
  evade and one shared bucket for every customer.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12, FastAPI, SQLAlchemy 2 (async), Alembic, FastAPI-Users (JWT), Pydantic v2 |
| Geospatial | PostgreSQL + PostGIS, GeoAlchemy2, Shapely, pyproj (ITM ⇄ WGS84) |
| Data pipeline | httpx, Playwright, PyMuPDF, Tesseract OCR, OpenCV, OpenAI structured outputs (fallback extraction) |
| Exports | ReportLab + python-bidi (Hebrew PDF), XlsxWriter (live formulas) |
| Frontend | Next.js 15 (App Router), React 18, TypeScript, Mantine 7, react-leaflet |
| Quality | pytest (~500 test functions), mutation checks, `tsc --noEmit`, GitHub Actions with PostGIS service |
| Deployment | Docker, Render (API and web), Neon (Postgres), Cloudflare (DNS; Workers for the static dossier site) |

## Repository layout

| Path | What it is |
|---|---|
| [`apps/shaked-engine/`](apps/shaked-engine/) | **The product.** FastAPI backend, Next.js frontend, Alembic migrations, tests and demo tooling. |
| [`apps/dossier/`](apps/dossier/) | Static Cloudflare Workers page with an interactive building dossier. |
| [`POC/`](POC/) | The earlier proof of concept. Reference only, but the engine still seeds parcels and the city boundary from `POC/layer_a/data`, so it must not be moved until the migration tracked in issue #42. |
| [`render.yaml`](render.yaml) | Render Blueprint: both services, environment and health check. |
| [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | CI: migrations, tests, mutation checks, full seed, sellability check. |

```
apps/shaked-engine/
├── backend/
│   ├── app/
│   │   ├── api/v1/            # routers: scan and candidates, dossiers, account, admin, unit mix
│   │   ├── cities/herzliya/   # gate chain, assessment, dossier, exports, seeding
│   │   ├── services/          # economic (Report 0, betterment), market data, unit mix, deliveries
│   │   ├── pipeline/          # PDF preprocessing, OCR, structured extraction
│   │   ├── sources/           # paced HTTP clients for public sources and the archive
│   │   └── core/              # config, database, auth, queue, rate limits
│   ├── alembic/               # schema migrations
│   ├── scripts/               # demo setup / preflight / reset, check_surfaces, audit_db
│   └── tests/
└── frontend/                  # Next.js + react-leaflet
```

## Run locally

Requires Docker (or a local PostgreSQL with PostGIS), Python 3.12 with [`uv`](https://docs.astral.sh/uv/),
and Node 22. Full instructions, including Windows and troubleshooting, are in
[`apps/shaked-engine/README.md`](apps/shaked-engine/README.md#run-locally).

```bash
# 1. Database (Postgres + PostGIS)
cd apps/shaked-engine && docker compose up -d db

# 2. Backend
cd backend
uv venv --python 3.12 --seed .venv
uv pip install --python .venv/bin/python -r requirements.txt -r requirements-dev.txt
cp .env.example .env                                    # set a fixed JWT_SECRET
.venv/bin/alembic upgrade head
.venv/bin/python -m app.cities.herzliya.seed_layer_a    # 699 Herzliya parcels + assessment
.venv/bin/uvicorn app.main:app --port 8000

# 3. Frontend (new terminal)
cd apps/shaked-engine/frontend
npm install && npx next dev -p 3000
```

Open <http://localhost:3000>. On `localhost` the app signs in automatically as a development
user. The seeding step needs no network: all source files are checked in under `POC/layer_a/data`.

### Tests

```bash
cd apps/shaked-engine/backend
.venv/bin/python -m pytest -q                                   # full suite
.venv/bin/python scripts/check_surfaces.py                      # screen = PDF = Excel
.venv/bin/python tests/mutations.py "$(pwd)/.venv/bin/python"   # tests fail when rules break
cd ../frontend && npx tsc --noEmit                              # frontend types
```

## Status and limitations

This is a working pilot, deployed and demoed, not a finished commercial product.

- **City coverage:** Herzliya only. Tel Aviv-Yafo is a documented stub in
  [`app/cities/tel_aviv/`](apps/shaked-engine/backend/app/cities/tel_aviv/README.md).
- **Payments are not integrated.** Packages are bought through a hand-off to the sales team,
  and credits are granted by an admin.
- **The screening is a decision aid, not legal advice or a signed appraisal.** Dossiers say
  what was measured, what was estimated and what is still missing.
- **Free-tier hosting:** the first visit after idle can take 30–60 seconds while the services
  wake up.

## Documentation

| Document | Contents |
|---|---|
| [`apps/shaked-engine/README.md`](apps/shaked-engine/README.md) | Full local setup, users and credits, email, rate limits |
| [`apps/shaked-engine/PRODUCT_STRUCTURE.md`](apps/shaked-engine/PRODUCT_STRUCTURE.md) | What exists, data model, valuation and cost pipelines |
| [`apps/shaked-engine/DEPLOY.md`](apps/shaked-engine/DEPLOY.md) | Render + Neon + Cloudflare deployment |
| [`POC/layer_a/data/DATA_LAW.md`](POC/layer_a/data/DATA_LAW.md) | What may be collected and stored (Hebrew) |
| [`POC/layer_a/data/DOCUMENTS.md`](POC/layer_a/data/DOCUMENTS.md) | Register of the policy documents that decide eligibility (Hebrew) |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Conventions, merging rules, tests that guard the product |

## Credits

Built together by a small team in September 2026; see the [contributors](https://github.com/talmaikel/gng139/graphs/contributors). Hero photo of Herzliya:
Lev Tsimbler, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), via Wikimedia
Commons.
