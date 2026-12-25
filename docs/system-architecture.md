# System architecture

The planned system is a monorepo containing a Next.js/TypeScript frontend and NestJS/TypeScript microservices. Client requests enter through the API gateway, which routes to independently owned domain services. PostgreSQL with Prisma is the planned persistence technology; each domain service owns its database. Redis is a planned supporting component.

The service boundaries are identity, organization, patient, appointment, notification, and audit. RabbitMQ and event-driven communication are future integration points. No applications, service communication, or infrastructure are configured in this repository yet.
