# Identity Service

- **Responsibility:** own identity and authentication concerns, including planned JWT access tokens, refresh-token lifecycle, and identity-associated roles.
- **Business domain:** accounts, credentials, and identity-level authorization data.
- **Database ownership:** its own PostgreSQL database and service-local Prisma schema/migrations; no other service writes to it.
- **Expected communication:** serves authentication-related requests via the API gateway and may provide identity/role context to other services. Cross-service event publication is a future integration point.

No authentication or authorization logic is implemented.
