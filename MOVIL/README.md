# Mantix mobile

Android app for Mantix (Flutter, `com.suleysuarez.mantix`). It consumes its own FastAPI API, included in [`backend/`](backend/README.md). The user interface is in Spanish. Project overview in the [main README](../README.md).

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Authentication](#authentication)
- [Architecture](#architecture)
- [Testing](#testing)
- [Open items and limits](#open-items-and-limits)
- [Further documentation](#further-documentation)

## Features

Each module shows up only if the person holds the permission; the backend enforces the real authorization.

| Module | What it does | Entry permission |
| --- | --- | --- |
| Dashboard and inbox | Home screen chosen by permissions; inbox of assigned tickets | `dashboard:ver`, `tickets:ver_asignados` |
| My requests | List, view and create requests | `solicitudes:ver` |
| Pending requests | Triage board: classify, assign and reject | `solicitudes:ver_todos` |
| Tickets | List, board by status, detail and status changes | `tickets:ver`, `ver_asignados` or `ver_todos` |
| Equipment | Catalog, detail, registration with attachments and export | `equipos:ver` |
| Technicians | List, detail, registration, editing and availability | `tecnicos:ver` |
| Maintenance | Calendar, plans, scheduling and completion | `mantenimiento:ver` |
| Inventory | Parts and supplies, with stock movements | `inventario:ver` |
| Reports | Preview, PDF and Excel export, history | `reportes:ver` |
| Users and roles | Accounts, pending users, role assignment; roles are read-only | `usuarios:ver` |
| Settings | Organization, request categories, priorities and system health | `configuracion:ver` |
| Profile and notifications | Own data, photo and notification inbox | any session |

## Requirements

- Flutter with Dart 3.13 or later, and the Android SDK.
- Docker with Docker Compose v2.
- A PostgreSQL database (the project uses [Neon](https://neon.tech)).

## Getting started

Run every command inside `MOVIL/`.

**1. Configure the backend.** Copy `backend/.env.example` to `backend/.env` and set:

| Variable | Value |
| --- | --- |
| `DATABASE_URL` | Neon `postgresql://...` connection string, with SSL (do not use `db` as the host) |
| `MOBILE_JWT_SECRET` | Random secret of at least 32 bytes |

Email (SMTP or Brevo) is optional: see [`backend/README.md`](backend/README.md). Never commit the `.env` file.

> If the web and the app must share users and data, use the same database as `WEB/backend`, and read [Two backends](../README.md#two-backends-what-to-watch-out-for) first.

**2. Apply the migrations** (once, and whenever there are new ones):

```bash
docker compose run --build --rm backend alembic upgrade head
```

**3. Start the API** on port 8001:

```bash
docker compose up --build -d
```

**4. Run the app:**

```bash
cp dart_defines.example.json dart_defines.json   # ignored by Git
flutter pub get
flutter run --dart-define-from-file=dart_defines.json
```

| App variable | Purpose | Default |
| --- | --- | --- |
| `API_BASE_URL` | Backend URL | `http://10.0.2.2:8001` |
| `APP_VERSION` | Sent as `X-App-Version` | `1.0.0` |

**Where to connect:**

- **Emulator:** `http://10.0.2.2:8001` (the computer's `localhost`).
- **Phone over USB:** run `adb reverse tcp:8001 tcp:8001` and use `API_BASE_URL=http://localhost:8001`.

Plain HTTP is allowed only in debug builds. A release build needs an HTTPS API.

## Authentication

The app signs in with email and password through `/mobile-auth/register` and `/mobile-auth/login`. The backend signs its own token, which the app keeps in `flutter_secure_storage`. The web app still uses Clerk, and the mobile API accepts both kinds of token. No secret is ever bundled in the app.

- Creating an account does **not** verify the email: the person gets in right away but waits until an administrator assigns a role. Anyone can therefore register someone else's address, which is why new accounts get no role on their own.
- On an empty database, the first account registered is the administrator.
- Permissions come from `GET /auth/me`. No roles means "pending approval"; roles with no permissions means "no access assigned".
- The token lasts 480 minutes and is not refreshed. Signing out ends the session on every device.

## Architecture

State management with BLoC, HTTP with Dio and routing with `go_router`.

```text
lib/
  main.dart
  pages/         full screens, one per route
  widgets/       reusable components
  bloc/          one Bloc per flow (_bloc, _event, _state)
  repositories/  data access per module
  models/        data classes (Equatable, hand-written fromJson)
  services/      HTTP client, token provider, files and sharing
  core/          app, configuration, errors, formatting, routing, theme and validation
assets/          images
test/            tests, mirroring lib/
backend/         FastAPI API for the app
docs/            API, error codes and permissions
```

`pages`, `widgets`, `bloc`, `repositories` and `models` are split into one folder per module. A new module `example` adds `models/example/`, `repositories/example/`, `bloc/example/`, `pages/example/`, its route in `core/routing/app_router.dart` and its tests in `test/`.

Code rules:

- Screens only use `BlocBuilder`, `BlocListener` or `BlocSelector`; they never call Dio or repositories.
- The app decides by permission, never by role name.
- Errors are translated from the backend `code` field, with no internal details.
- Colors come from `core/theme`; touch targets are at least 48 px.

## Testing

```bash
flutter analyze
flutter test
```

Backend tests are explained in [`backend/README.md`](backend/README.md#tests): they only run against a local database whose name ends in `_test`, never against Neon.

## Open items and limits

- Push notifications and QR scanning: not built.
- Delivery: the launcher icon is the Flutter default and release builds are signed with the debug key.
- No token refresh: the person signs in again when it expires.
- Attachments are read-only in the request detail.
- Some screens are covered by automated tests but still need a check on a real phone.

## Further documentation

- [Mobile backend](backend/README.md): email, limits, sessions and tests
- [API reference](docs/api-reference.md)
- [Error codes](docs/error-codes.md)
- [Permission matrix](docs/rbac-matriz.md)
