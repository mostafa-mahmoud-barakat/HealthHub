# Backend workflow

Backend work belongs in the owning directory under `services/`. Each NestJS service is planned to have `src/modules/`, `src/common/`, `src/config/`, `src/infrastructure/`, a future entry point, tests, and service-local Prisma schema/migrations when it owns domain data.

The API gateway is a routing boundary and has no domain database. Domain services own their logic and data; define explicit contracts for cross-service interactions and avoid direct access to another service's database. No NestJS application code has been generated.
