# Organization Service

- **Responsibility:** manage healthcare organizations, clinics, hospitals, departments, doctors, and staff membership.
- **Business domain:** organization structure and provider/staff association with a tenant.
- **Database ownership:** its own PostgreSQL database and service-local Prisma schema/migrations; no other service writes to it.
- **Expected communication:** receives client requests through the API gateway; coordinates with identity for identity context and with appointment for organization/provider scheduling context through explicit service contracts.

Tenant authorization boundaries and inter-service contracts remain to be designed and implemented.
