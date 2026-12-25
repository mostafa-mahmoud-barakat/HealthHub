# Repository structure

- `apps/web/`: Next.js App Router frontend; `src/features/` contains business-area locations, `src/store/` is for Redux Toolkit state, and `src/services/api/` is reserved for RTK Query definitions.
- `services/`: `api-gateway/` plus identity, organization, patient, appointment, notification, and audit NestJS service boundaries. Each domain service has its own source, tests, and Prisma placeholder.
- `packages/`: intended for cross-service shared types, contracts, and utilities; not for service-owned business logic.
- `database/`: explicit per-domain database ownership locations. Schemas and migrations are service-local under `services/<service>/prisma/`.
- `infrastructure/`: future Docker, PostgreSQL, Redis, RabbitMQ, and monitoring assets.
- `docs/`: architecture and workflow documentation; `scripts/`: future maintenance scripts.
- `.github/`: reserved for issue templates and workflows.

Empty folders use `.gitkeep` so Git preserves the proposed structure.
