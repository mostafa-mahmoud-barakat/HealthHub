# Authorization flow

Authorization is planned to combine role-based access control (RBAC) with tenant-based authorization. Identity is responsible for identity-associated roles; services must enforce authorization for the data and operations they own, including tenant boundaries.

Exact role definitions, claims, policy evaluation, and cross-service trust contracts remain design work. Do not treat authentication as proof of tenant access. No authorization checks are implemented.
