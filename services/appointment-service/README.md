# Appointment Service

- **Responsibility:** own appointment scheduling and appointment lifecycle.
- **Business domain:** appointments and their relationship to patients, providers, and organizations.
- **Database ownership:** its own PostgreSQL database and service-local Prisma schema/migrations; no other service writes to it.
- **Expected communication:** receives requests through the API gateway and coordinates with patient and organization services through explicit contracts. Notifications may be requested through a future asynchronous integration.

Availability rules, booking workflows, and APIs are not implemented.
