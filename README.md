# MatPotLib: Smart Plant Monitoring

[![CI](https://github.com/MatPotLib-SD/MatPotLib/actions/workflows/ci.yml/badge.svg)](https://github.com/MatPotLib-SD/MatPotLib/actions/workflows/ci.yml)

MatPotLib is a smart plant pot and companion mobile app, built as a UCF Senior Design project and selected for the UCF CECS Senior Design Showcase. An ESP32 in the pot measures soil moisture, temperature, humidity and light, sends a reading to a cloud API every 15 minutes, and the app alerts you when your plant's conditions drift outside the ideal range for its species.

**Demo video:** <https://youtu.be/2cYkosd5uLk>

## Architecture

```mermaid
flowchart LR
    pot["Smart pot<br/>Arduino Nano ESP32<br/>moisture · BME280 · BH1750"]
    api["NestJS REST API<br/>(Docker, Azure Container Apps)"]
    db[("Supabase<br/>Postgres + Auth")]
    app["Mobile app<br/>Expo / React Native"]
    push["Expo Push"]
    llm["GPT-4o mini<br/>(species data fallback)"]

    pot -- "HTTPS POST reading<br/>(device token)" --> api
    app -- "REST (Supabase JWT)" --> api
    app -- "sign-in" --> db
    api -- "store readings, alerts" --> db
    api -- "out-of-range alert<br/>(2 h cooldown)" --> push
    push --> app
    api -. "missing care fields" .-> llm
```

1. The pot takes a trimmed median of several sensor samples and POSTs a reading every 15 minutes, authenticated with a per-device token.
2. The API validates the token and payload, stores the reading, and compares it with the plant species' ideal ranges.
3. If a value is out of range (and the 2-hour alert cooldown has passed), the API creates an alert and sends an Expo push notification.
4. The app signs users in with Supabase Auth and calls the API with the user's JWT for plants, devices, charts and alerts.

## Features

- **Pot firmware:** Wi-Fi setup through a captive portal (no credentials compiled in), sensor sampling with outlier trimming, HTTPS upload.
- **Mobile app:** email sign-up with a verification code, password reset, onboarding, claiming a pot with a claim code, per-plant dashboards with history charts, alerts and push notifications, settings.
- **Species data:** ideal ranges for 5,534 species seeded from MiFloraDB; missing care fields are filled with GPT-4o mini + web search, and a `source` column records whether a species row came from the dataset or the model.
- **Event mode:** an on-demand "capture, change something, capture again" activity used at outreach events (see [docs/TABLING_RUNBOOK.md](docs/TABLING_RUNBOOK.md)).

## Tech stack

| Area | Tools |
|---|---|
| Mobile | React Native, Expo, TypeScript |
| Backend | NestJS, TypeScript, Docker |
| Data & auth | Supabase (PostgreSQL, Auth, row-level security) |
| Hardware | Arduino Nano ESP32, capacitive soil moisture sensor, BME280, BH1750, PlatformIO |
| Cloud & CI | Azure Container Apps, Azure Container Registry, GitHub Actions |
| AI | OpenAI GPT-4o mini (Responses API with web search) |

## Repository layout

| Path | What |
|---|---|
| [`app/`](app) | Expo React Native app |
| [`backend/`](backend) | NestJS API: ingest, plants, devices, species, alerts, push |
| [`firmware/`](firmware) | PlatformIO project for the Arduino Nano ESP32 |
| [`db/`](db) | Supabase migrations, SQL tests, MiFloraDB import and enrichment script |
| [`scripts/`](scripts) | Device simulator, demo seeding and alert trigger, for testing without hardware |
| [`docs/`](docs) | Implementation spec and event-mode runbooks |
| [`DEPLOYMENT.md`](DEPLOYMENT.md) | Step-by-step cloud setup from scratch |

## Testing and CI

Every pull request and every push to `main` runs [`ci.yml`](.github/workflows/ci.yml):

| Job | Checks |
|---|---|
| backend | lint, build, Jest unit tests, Jest + Supertest end-to-end tests (Supabase replaced with an in-memory fake, Expo push mocked) |
| app | lint, `tsc --noEmit`, Node test runner tests |
| database | migrations and invariants on a throwaway Postgres 17 service, plus two-connection race tests using `dblink` |
| firmware | PlatformIO compile of both board environments, with placeholder secrets |
| simulator | type check and simulator tests |

When CI passes on a push to `main` that changed `backend/`, [`deploy.yml`](.github/workflows/deploy.yml) builds the API's Docker image from that commit and pushes it to Azure Container Registry, tagged with the commit SHA and `latest`. An image is never built from a commit that failed CI. Rolling the new image out to Azure Container Apps is a manual step (see [docs/RUNNING.md](docs/RUNNING.md#deploying-the-backend)).

[`ios-sideload.yml`](.github/workflows/ios-sideload.yml) builds an unsigned iOS `.ipa` on a macOS runner, for installing on an iPhone without a paid Apple Developer account (see [docs/RUNNING.md](docs/RUNNING.md#installing-on-an-iphone-without-a-developer-account)).

## Running it

You can run the whole system without hardware: the simulator in `scripts/` stands in for the pot. See **[docs/RUNNING.md](docs/RUNNING.md)** for local setup, app modes and deployment.

## Dataset attribution

Species ideal ranges are seeded from **MiFloraDB** (<https://github.com/khronimo/MiFloraDB>), file `PlantDB_5335_U0.csv` (5,534 species despite the file name), licensed **GPL-3.0**. The `source` column distinguishes `MiFloraDB` rows from rows enriched by the model (`llm`).
