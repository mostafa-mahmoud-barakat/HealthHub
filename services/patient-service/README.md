# Patient Service

- **Responsibility:** own patient-facing profile and patient domain information.
- **Business domain:** patient identity linkage and patient profile data.
- **Database ownership:** its own PostgreSQL database and service-local Prisma schema/migrations; no other service writes to it.
- **Expected communication:** receives requests through the API gateway and coordinates with identity for authenticated identity context and appointment for patient scheduling context through explicit service contracts.

No patient records, entities, or APIs are implemented.
