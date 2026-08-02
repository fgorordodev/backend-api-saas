# Multi-Tenancy

## User Types

- SYSTEM
- CUSTOMER

Rules:

- SYSTEM users never belong to a tenant.
- CUSTOMER users always belong to exactly one tenant.
- Tenant context is derived from authenticated identity.
- Repository queries must include tenant scope.
