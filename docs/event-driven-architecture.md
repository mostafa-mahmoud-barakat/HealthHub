# Event-driven architecture and future patterns

The initial architecture may use request/response communication through the API gateway. RabbitMQ, event-driven communication, and background jobs are planned future integration points and are not configured.

Future design work should evaluate:

- **Transactional Outbox Pattern:** reliably publish events alongside a service's own database transaction.
- **Saga Pattern:** coordinate multi-service workflows with explicit completion and compensation behavior.
- **Idempotency:** safely handle retries and duplicate requests or messages.
- **Event-driven communication:** define versioned contracts, ownership, delivery guarantees, and failure handling.

These are architectural intentions, not implemented mechanisms.
