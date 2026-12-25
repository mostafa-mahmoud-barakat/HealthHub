# API Gateway

- **Responsibility:** client-facing entry point that routes requests to backend services and provides a boundary for shared request concerns.
- **Business domain:** request routing and API composition; it does not own healthcare domain data.
- **Database ownership:** none. Domain data remains with its owning service.
- **Expected communication:** request/response calls to identity, organization, patient, appointment, notification, and audit services as needed. Asynchronous messaging is a future option, not configured.

The gateway is a proposed NestJS service boundary. No controllers, endpoints, or runtime configuration are implemented.
