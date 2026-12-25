# Notification Service

- **Responsibility:** own notification preferences and notification delivery workflows.
- **Business domain:** notification requests, delivery status, and preferences.
- **Database ownership:** its own PostgreSQL database and service-local Prisma schema/migrations; no other service writes to it.
- **Expected communication:** accepts requests via the API gateway and is a planned consumer of service events or background jobs for delivery. RabbitMQ and job processing are future integrations.

No delivery channels, workers, or APIs are implemented.
