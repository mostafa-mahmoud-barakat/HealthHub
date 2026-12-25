# Health Hub

Health Hub is a planned multi-tenant healthcare platform connecting patients with healthcare providers and the organizations that operate clinics and hospitals. This repository is a structure and architecture starting point; it does not yet contain a working application.

## Users and capabilities

- **Patients**: manage a profile, find care, and manage appointments.
- **Healthcare providers**: maintain professional and clinic information and coordinate care availability.
- **Organization staff**: manage organization facilities, departments, doctors, staff access, and appointments according to their roles.

Planned capabilities include patient and organization dashboards, clinic and hospital directories, doctor and department management, appointment workflows, notifications, and audit history. Authentication is planned around JWT access tokens and refresh tokens. Authorization is planned to combine role-based access control (RBAC) with tenant boundaries.

## Architecture

The monorepo separates a Next.js App Router frontend (`apps/web`) from independently owned NestJS services (`services/*`). The API gateway is the client-facing entry point. Domain services own their business boundaries and communicate through the gateway for request/response interactions. Redis is a planned supporting component. RabbitMQ and asynchronous event-driven communication are future integration points, not configured here.

### Service responsibilities

| Service | Responsibility |
| --- | --- |
| `api-gateway` | Client entry point and routing boundary; no domain database. |
| `identity-service` | Identity, authentication, token lifecycle, and role-related identity data. |
| `organization-service` | Healthcare organizations, facilities, departments, providers, and staff membership. |
| `patient-service` | Patient-facing profile and patient domain data. |
| `appointment-service` | Appointment lifecycle and scheduling domain. |
| `notification-service` | Notification preferences and delivery records/workflows. |
| `audit-service` | Audit trail for significant platform actions. |

These are proposed boundaries; detailed contracts and workflows belong in the corresponding service and architecture documentation.

### Database ownership

Each domain service owns its PostgreSQL database and Prisma schema/migrations. Services must not share tables or write directly to another service's database. `database/` marks the ownership boundary for each domain's database-level documentation and operational assets; service-local Prisma placeholders live under each service. The API gateway does not own a domain database.

## Repository map

- `apps/web/` — frontend routes, business features, shared UI locations, Redux store, and separate RTK Query API-service location.
- `services/` — API gateway and independently developed backend services.
- `packages/` — future shared types, contracts, and utilities; keep domain logic in its owning service.
- `database/` — per-service database ownership boundaries.
- `infrastructure/` — planned Docker, PostgreSQL, Redis, RabbitMQ, and monitoring assets.
- `docs/` — architecture, workflows, and implementation roadmap.
- `scripts/` — future repository maintenance and developer scripts.

See [repository-structure.md](docs/repository-structure.md) for the detailed map and [team-workflow.md](docs/team-workflow.md) for workstream ownership.

## Where to work

| Workstream | Primary location |
| --- | --- |
| Frontend | `apps/web/` |
| API Gateway | `services/api-gateway/` |
| Identity & Authentication | `services/identity-service/` |
| Organization Management | `services/organization-service/` |
| Patient Management | `services/patient-service/` |
| Appointment Management | `services/appointment-service/` |
| Notifications | `services/notification-service/` |
| Audit & Infrastructure | `services/audit-service/`, `infrastructure/`, and `docs/` |

Shared packages are for stable cross-boundary contracts and utilities, not a shortcut around service ownership. Contribution conventions are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Current status

This repository intentionally contains only directories, placeholders, and architecture documentation. No dependencies, applications, APIs, database entities, or runtime infrastructure have been initialized. Planned future integration points include the Transactional Outbox Pattern, Saga Pattern, idempotency, event-driven communication, and background jobs; see [event-driven-architecture.md](docs/event-driven-architecture.md).
