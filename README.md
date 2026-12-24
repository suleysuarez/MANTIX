# Mantix

[![CI](https://github.com/suleysuarez/MANTIX/actions/workflows/ci.yml/badge.svg)](https://github.com/suleysuarez/MANTIX/actions/workflows/ci.yml)

Maintenance management system for technology equipment: equipment catalog, requests and tickets with a guarded state workflow, technicians, preventive maintenance, inventory, reports, users with roles and permissions, and an audit trail. The user interface of both apps is in Spanish.

## Applications

| Folder | What it is | Stack | Sign-in | Docs |
| --- | --- | --- | --- | --- |
| [`WEB/`](WEB/README.md) | Web app and its API | Angular, FastAPI, PostgreSQL | Clerk | [Web README](WEB/README.md) |
| [`MOVIL/`](MOVIL/README.md) | Android app and its API | Flutter, FastAPI | Mantix email and password | [Mobile README](MOVIL/README.md) |

```mermaid
flowchart LR
    Web(["Angular<br/>WEB/frontend"]) --> ApiWeb["FastAPI<br/>WEB/backend<br/>port 8000"]
    App(["Flutter<br/>MOVIL"]) --> ApiMobile["FastAPI<br/>MOVIL/backend<br/>port 8001"]
    ApiWeb --> DB[("PostgreSQL")]
    ApiMobile --> DB
    ApiWeb -.-> Clerk["Clerk"]
    ApiMobile -.-> Clerk
```

Both apps use the same authorization model: roles and permissions stored in the database.

## Repository layout

```text
.
├── WEB/                 web application
│   ├── backend/         FastAPI API used by the web
│   ├── frontend/        Angular
│   ├── docs/            architecture, authentication, deployment, domain, API and permissions
│   └── docker-compose.yml
├── MOVIL/               Android application
│   ├── lib/             Flutter code
│   ├── test/            tests
│   ├── backend/         FastAPI API used by the app (copy of the web one, with its own changes)
│   ├── docs/            mobile API, error codes and permissions
│   └── docker-compose.yml
└── .github/workflows/   continuous integration
```

## Quick start

**Web** (API, local database and frontend on <http://localhost:4200>):

```bash
cd WEB
cp backend/.env.example backend/.env      # Clerk keys
docker compose up --build
```

**Mobile** (API on port 8001 and the app on an emulator or phone):

```bash
cd MOVIL
cp backend/.env.example backend/.env      # DATABASE_URL and MOBILE_JWT_SECRET
docker compose up --build -d
cp dart_defines.example.json dart_defines.json
flutter pub get
flutter run --dart-define-from-file=dart_defines.json
```

The mobile database needs its migrations applied before the first start; see the [mobile README](MOVIL/README.md#getting-started) for every step.

## Two backends: what to watch out for

`MOVIL/backend` started as a copy of `WEB/backend` and now has changes the web one lacks (native authentication, filters and error codes). Going back to a single backend is the goal; it has not been done yet.

- A fix made in one does **not** reach the other on its own.
- The mobile backend has **extra database migrations**. If both point to the same database, once it is migrated from `MOVIL/backend`, Alembic in `WEB/backend` no longer recognizes the database revision and its migration commands fail.
- The first person to sign in on an empty database becomes administrator. Do it yourself before sharing the URL.

## Continuous integration

| Workflow | What it checks |
| --- | --- |
| [`ci.yml`](.github/workflows/ci.yml) | Web: backend lint, types, migrations, tests and coverage; frontend lint, build and tests; Docker images. Mobile app: `flutter analyze` and `flutter test` |
| [`mobile-backend.yml`](.github/workflows/mobile-backend.yml) | Mobile backend: lint, OpenAPI contract and generated documents |

The mobile backend test suite with a database does not run in CI yet.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture](WEB/docs/architecture.md) | Layers and request flow |
| [Domain model](WEB/docs/domain-model.md) | Database design |
| [Web authentication](WEB/docs/authentication.md) | Clerk integration |
| [Deployment](WEB/docs/deployment.md) | Operations and release checklist |
| [Web API](WEB/docs/api-reference.md) · [Mobile API](MOVIL/docs/api-reference.md) | Endpoints and the permission of each one |
| [Web permissions](WEB/docs/rbac-matriz.md) · [Mobile permissions](MOVIL/docs/rbac-matriz.md) | Permissions per role |
| [Mobile error codes](MOVIL/docs/error-codes.md) | Stable API codes |

## Author and license

Suley Yariza Suárez Buitrago. Academic project. All rights reserved.
