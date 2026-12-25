# Implementation roadmap

This is a proposed sequence, not a commitment or delivery schedule:

1. Agree on service boundaries, API contracts, tenant model, and authentication/authorization decisions.
2. Select monorepo tooling and initialize the frontend, gateway, and service applications in reviewed changes.
3. Define service-owned database schemas and migrations without shared database writes.
4. Implement and validate core identity, organization, patient, and appointment workflows.
5. Add notifications, audit delivery, and operational observability.
6. Evaluate RabbitMQ, background jobs, idempotency, the Transactional Outbox Pattern, and Saga coordination where justified.

No roadmap item is implemented by this repository skeleton.
