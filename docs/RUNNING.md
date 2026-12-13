# Running MatPotLib

How to run the backend, the simulator and the app locally, how the app modes differ, and how the backend is deployed. Cloud setup from scratch (Supabase, Azure, device provisioning) is in [DEPLOYMENT.md](../DEPLOYMENT.md).

## Prerequisites

- Node.js 24
- A Supabase project with the migrations applied (see [DEPLOYMENT.md](../DEPLOYMENT.md))
- Expo Go on a phone, or an Android/iOS simulator
- Optional: Docker Desktop (Linux containers) to run the app without installing Node on the host

Each package has a `.env.example`; copy it to `.env` and fill it in. Never commit `.env` files.

| File | Main values |
|---|---|
| `backend/.env` | Supabase URL, service-role key, JWKS URL, Expo access token; optional `OPENAI_API_KEY` |
| `scripts/.env` | Supabase URL and service-role key, demo account, and the simulated device's API URL, ID and token |
| `app/.env` | `EXPO_PUBLIC_BACKEND_URL`, Supabase URL and anon key, demo/event-mode flags |
| `db/.env` | Supabase URL and service-role key; optional `OPENAI_API_KEY` for species enrichment |

## Quick start (no hardware)

```bash
# 1. Backend API
cd backend
npm ci
cp .env.example .env
npm run start:dev

# 2. In a second terminal: demo user + device + plant + 48 h of readings,
#    then a simulated pot that keeps posting readings
cd scripts
npm ci
cp .env.example .env
npm run seed:demo
npm run sim

# 3. In a third terminal: the app
cd app
npm ci
cp .env.example .env
npm start
```

`backend/test/api.http` has every endpoint pre-filled for manual API testing.

## App modes

Run these from the repository root. All modes use the backend and Supabase project configured in `app/.env`; there is no separate demo database.

| Mode | What it does | Command |
|---|---|---|
| Normal | Regular sign-in, plant monitoring, reports and alerts | `npm --prefix app start -- --tunnel --go` |
| Demo | Signs straight into the seeded demo account and skips onboarding | `npm --prefix app run demo -- --tunnel --go` |
| Event (tabling) | Staff sign-in, on-demand sensor captures, before/now comparison, group reset. Needs event firmware and a device enabled for events on the server | `npm --prefix app run tabling -- --tunnel --go` |

Inside `app/` the same commands are `npm start`, `npm run demo` and `npm run tabling` (with the same flags after `--`).

- Scan the QR code in the terminal with Expo Go and keep the server running. Stop it with Ctrl+C before switching modes; the launchers clear Metro's cache for you.
- `EXPO_PUBLIC_*` values are inlined into the bundle, which is why the launchers clear the cache. For normal runs keep `EXPO_PUBLIC_DEMO_MODE=false`.
- On physical iPhones, Expo CLI and Expo Go must be signed in to the same Expo account.
- Event mode is configured separately from demo login. Follow [TABLING_RUNBOOK.md](TABLING_RUNBOOK.md) for the full rollout. When an event device is retired, set its server-side `tabling_enabled` to `false` to restore normal alerts; switching the app back to normal mode doesn't change that setting.

### Networking tips

- `--tunnel` routes the phone's connection to Metro through Expo. Without it, the phone must reach your computer directly on the LAN, which fails on networks that isolate clients from each other (common on campus and apartment Wi-Fi): Expo Go just spins.
- The tunnel only covers Metro. `EXPO_PUBLIC_BACKEND_URL` must be reachable from the phone: use the hosted API URL, not `localhost` (on the phone, `localhost` is the phone).
- The hosted API scales to zero, so the first request after it has been idle can take 10 to 25 seconds.

## Running the app with Docker

No Node.js or npm needed on the host:

```bash
# normal app
docker compose up --build --no-log-prefix app

# event mode
docker compose up --build --no-log-prefix tabling
```

- Run one mode at a time. After the first build you can drop `--build`; add it back after changing source or dependencies (source is copied into the image).
- `app/.env` is passed in at runtime and isn't baked into the image; after editing it, run Compose again to recreate the container.
- Expo credentials persist in a Docker volume. To sign in: `docker compose run --rm app npx expo login`, then start the app again.
- Stop and remove the containers with `docker compose --profile tabling down`.

## Sharing a build with EAS Update

To let someone try the app without running a dev server:

```bash
cd app
npx eas-cli login
npx eas init               # writes the project ID into app.json (push tokens need it)
npx eas update:configure
npx eas update --branch preview --message "<what changed>"
```

The output gives a link and QR code that open the app in Expo Go against the hosted API. Decide on `EXPO_PUBLIC_DEMO_MODE` before publishing, because `EXPO_PUBLIC_*` values are fixed at publish time. Push notifications work in Expo Go on iOS only (Android Expo Go dropped them in SDK 53).

## Installing on an iPhone without a developer account

The **iOS unsigned .ipa (Sideloadly)** workflow ([`ios-sideload.yml`](../.github/workflows/ios-sideload.yml)) builds an unsigned Release `.ipa` on a GitHub macOS runner. It runs on pushes to `pres-dev` that change `app/`, or manually from the Actions tab.

1. Add the repository secrets `EXPO_PUBLIC_BACKEND_URL`, `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY` (public client values; they end up in the app anyway).
2. Run the workflow and download the `MatPotLib-ipa` artifact from the run page (kept 14 days).
3. Install it with Sideloadly, which signs it with a free Apple ID at install time.

Push notifications don't work with free Apple ID signing.

## Tests

```bash
cd backend && npm test          # unit tests (alert evaluation, ingest validation)
cd backend && npm run test:e2e  # ingest -> alert -> push, with Supabase and Expo faked
cd app && npm run lint && npm run typecheck && npm test
cd scripts && npm run test:sim:tabling
```

The SQL tests in `db/test/` must only run against a fresh, disposable PostgreSQL database; CI runs them in a throwaway Postgres 17 service.

## Firmware

The firmware is a PlatformIO project in `firmware/` with two environments: `arduino_nano_esp32` (normal) and `arduino_nano_esp32_tabling` (event mode). Copy `firmware/include/secrets.h.example` to `secrets.h` and fill it in before flashing. Wi-Fi credentials aren't compiled in: on first boot the board opens a setup portal you join from a phone. Board setup, wiring and soil-probe calibration are in [firmware/ARDUINO_IDE.md](../firmware/ARDUINO_IDE.md).

## Deploying the backend

1. Merge to `main`. Once CI passes, and if `backend/` changed, the **Build backend image** workflow builds the Docker image and pushes it to Azure Container Registry tagged with the commit SHA and `latest` (about 3 to 5 minutes after CI). You can also start it by hand from the Actions tab.
2. When that workflow is green, roll the new image out to Azure Container Apps:

   ```bash
   az containerapp update -n <container-app> -g <resource-group> \
     --image "<registry>.azurecr.io/<image>:$(git rev-parse HEAD)"
   ```

The rollout is manual because the university's Azure tenant doesn't let students create the service principal that CI would need to update the Container App.
