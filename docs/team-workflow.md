# Team workflow

Work is organized by independently owned areas:

- Frontend: `apps/web/`
- API Gateway: `services/api-gateway/`
- Identity & Authentication: `services/identity-service/`
- Organization Management: `services/organization-service/`
- Patient Management: `services/patient-service/`
- Appointment Management: `services/appointment-service/`
- Notifications: `services/notification-service/`
- Audit & Infrastructure: `services/audit-service/` and `infrastructure/`

Each service team owns its service code, contracts, and database schema/migrations. Cross-service changes should be coordinated with all affected owners; shared packages should contain only intentionally shared contracts and utilities. Branch, pull request, and review expectations are in [CONTRIBUTING.md](../CONTRIBUTING.md). No individuals or team accounts are assigned here.
