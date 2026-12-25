# Contributing

Health Hub is organized so work can proceed independently by frontend, service, and infrastructure workstream. Before a change, check the owning area README and relevant architecture documents. Keep business logic and data ownership within the responsible service.

## Branches

Create a short descriptive branch from the repository's agreed-upon integration branch:

- `feat/<area>-<description>` for planned capabilities
- `fix/<area>-<description>` for corrections
- `docs/<area>-<description>` for documentation
- `chore/<area>-<description>` for repository maintenance

Use the area or service name where practical (for example, `appointment` or `web`). Do not include personal or sensitive information in branch names.

## Pull requests

Open a pull request with a concise title and description of intent, scope, and affected areas. Link related issues when available, explain architecture or contract changes, and describe validation performed. Keep changes focused; request review from maintainers of every affected ownership area. Do not merge changes that cross service boundaries without agreement on the relevant contracts and ownership.

## Code ownership expectations

Ownership is by workstream, not by named individual:

- Frontend: `apps/web/`
- API gateway: `services/api-gateway/`
- Identity and authentication: `services/identity-service/`
- Organization management: `services/organization-service/`
- Patient management: `services/patient-service/`
- Appointment management: `services/appointment-service/`
- Notifications: `services/notification-service/`
- Audit and infrastructure: `services/audit-service/`, `infrastructure/`, and related architecture documentation

Changes to `packages/`, shared contracts, or cross-service architecture require review from the affected owners. Service owners maintain their own schemas and migrations; a service must not modify another service's database. No individual team assignments are made in this starter repository.

## Scope of this starter

The repository currently has no build, test, or lint commands configured. Add implementation and tooling only through focused, reviewed changes consistent with the architecture; do not treat empty placeholders as initialized applications.
