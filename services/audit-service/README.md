# Audit Service

- **Responsibility:** own the audit trail for significant platform actions.
- **Business domain:** audit records and traceable action history.
- **Database ownership:** its own PostgreSQL database and service-local Prisma schema/migrations; no other service writes to it.
- **Expected communication:** is expected to receive audit events from other services through a defined contract; the event transport is a future integration point.

Audit schemas, retention policies, and event consumers are not implemented.
