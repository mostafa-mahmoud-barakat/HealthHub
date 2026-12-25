# Database architecture

PostgreSQL and Prisma are the planned persistence stack. Identity, organization, patient, appointment, notification, and audit services each own a separate database. A service alone is responsible for its schema and migrations; shared database tables and cross-service writes are out of scope.

The service-local `prisma/schema.prisma` and `prisma/migrations/` paths are empty placeholders. The matching directories under `database/` reserve locations for database ownership documentation and future operational assets. No Prisma entities or database configuration are present.
