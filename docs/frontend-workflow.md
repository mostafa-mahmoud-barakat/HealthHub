# Frontend workflow

The frontend is planned as a Next.js App Router application with TypeScript. Route-group placeholders live under `apps/web/src/app/`; business-area organization belongs under `src/features/` (authentication, patient and organization dashboards, clinics, hospitals, doctors, departments, appointments, staff, notifications, and profiles).

Keep Redux Toolkit store organization under `src/store/` and RTK Query API service definitions under `src/services/api/`. Shared components, hooks, types, utilities, and libraries have separate locations under `src/`. These folders are placeholders only; no pages or components exist yet.
