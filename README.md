# FitApp – Gym, Cardio and Nutrition Tracker

Offline-first mobile app for iOS and Android. Everything works on the phone without a connection; signing in syncs data to the server across devices.

> The source code is private. This repository describes the product and its engineering.

## What it does

- **Workouts:** programs and templates, set logging (also by voice), workout summaries, stats and badges
- **Body map:** tappable front / back muscle map to explore exercises
- **Cardio** tracking
- **Nutrition:** calories and macros, water, barcode scanning (OpenFoodFacts), Turkish food catalog and recipes
- **Progress:** body measurements, body-fat %, progress photos with side-by-side comparison
- **Injuries:** pain / injury log with exercise warnings
- **Extras:** home-screen widget, Android ongoing-workout notification (custom native module), JSON backup export / import, kg / lb units
- **Personal trainer (PT) module:** trainers advise their clients on workouts and nutrition
- **AI recommendations:** workout and meal plan suggestions trained on trainer advice
- **Sign-in:** Google, Apple and email / password (JWT with refresh tokens)
- **Languages:** Turkish / English
- **Security:** internal security audit with prioritized fixes

## Offline-first sync

- Local SQLite database (Drizzle ORM, versioned migrations)
- Client pushes changed rows in batches, then pulls by cursor and applies them in one transaction
- Last-write-wins on `updatedAt`; deletes are soft deletes
- Server uses a per-user advisory lock and a gapless sequence cursor so a pull never skips rows
- Timestamps from devices are capped to defend against wrong clocks; rows are validated (table whitelist, size limit)
- Health-related data (injuries) syncs only with explicit consent and can be wiped from the server
- Photos are uploaded separately to S3-compatible storage
- Analytics and logs are queued locally (outbox) and sent when online

## Architecture

```
Expo / React Native app ── SQLite + Drizzle (source of truth on device)
        │  /v1/sync, /v1/photos, /v1/events
ASP.NET Core Minimal API ── PostgreSQL
        │                ── MinIO (photos)
        └─ Serilog → Seq, Grafana dashboards
Deployment: Docker Compose, Caddy (TLS), daily database + storage backups
```

## Tech stack

| Layer | Technologies |
|---|---|
| Mobile | Expo, React Native, TypeScript, Expo Router, expo-sqlite, Drizzle ORM, Reanimated, react-native-svg |
| Backend | .NET 10 Minimal API, EF Core 10, Npgsql, JWT, AWS S3 SDK (MinIO), Serilog |
| Infrastructure | Docker Compose, PostgreSQL, MinIO, Seq, Grafana, Caddy |
| Tests | Jest + React Native Testing Library (~130 cases), xUnit (auth, sync, ingest) |

## Screenshots

_Coming soon._
