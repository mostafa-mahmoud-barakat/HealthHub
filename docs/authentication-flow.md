# Authentication flow

Planned authentication is owned by the identity service and is expected to use JWT access tokens with refresh tokens. Clients will interact through the API gateway; token issuance, refresh, validation, storage, and revocation behavior must be designed before implementation.

This document records the intended ownership only. No token format, endpoint, credential handling, or authentication flow is implemented.
