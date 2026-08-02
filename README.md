# Multi-Tenant Backend Architecture

1. Purpose

This document defines the initial architecture for the company backend. The first release focuses on identity, authentication, role-based access control, tenant isolation, and a tenant-to-system support ticket workflow.

The design follows SOLID principles and Clean Architecture. Business rules remain independent from HTTP frameworks, ORMs, databases, token libraries, and external services.

2. Architectural goals

Prevent cross-tenant data exposure by design.

Keep authentication, authorization, tenancy, and support responsibilities separated.

Make framework and persistence implementations replaceable.

Model business invariants explicitly.

Support auditable system-user access to tenant data.

Enable future extension toward multiple tenant memberships per identity.

3. Clean Architecture layers

Domain

Contains entities, value objects, domain services, domain events, invariants, and domain errors. It has no dependency on infrastructure or delivery mechanisms.

Application

Contains use cases, input/output models, ports, authorization policies, transaction boundaries, and orchestration logic.

Interface adapters

Contains HTTP controllers, presenters, request validation, authentication guards, and mappings between transport models and application models.

Infrastructure

Contains database repositories, ORM models, password hashing, token generation, object storage, email, logging, and other external integrations.

Dependency direction:

Infrastructure -> Interface Adapters -> Application -> Domain

4. Bounded contexts

Identity and Access

Users

Credentials

Authentication

Sessions

Refresh-token rotation

Roles

Permissions

Role assignment

Tenancy

Tenant lifecycle

Tenant status

Tenant context resolution

Tenant isolation policies

Support

Support tickets

Public replies

Internal system notes

Assignment history

Status history

Attachments

Audit

Authentication events

Authorization-sensitive changes

System-user access to tenant data

Support actions

5. User and tenant model

Users have one of two types:

SYSTEM: internal platform users. They do not belong to a tenant.

CUSTOMER: customer users. They must belong to exactly one tenant in version one.

Required invariant:

A SYSTEM user must have tenant_id = null.

A CUSTOMER user must have a non-null tenant_id.

A tenant has an independent lifecycle. An active customer user cannot operate if its tenant is suspended or disabled.

Version-one limitation: a customer user belongs to only one tenant. A future evolution may separate platform identity from tenant_memberships to support one user belonging to several tenants.

6. Tenant isolation model

RBAC and tenant isolation solve different problems:

RBAC answers: what may this actor do?

Tenant isolation answers: on whose data may this actor act?

For tenant-owned operations, both checks are mandatory.

Trusted tenant context

The tenant identifier must be resolved from the authenticated user and validated session. It must never be trusted from request bodies, query parameters, route parameters, or arbitrary client headers.

A tenant execution context contains:

actor user ID

actor type

tenant ID

session ID

effective permissions

Repository rule

Every tenant-owned repository query must include the tenant ID in the database predicate.

Correct:

SELECT *
FROM support_tickets
WHERE id = :ticketId
  AND tenant_id = :tenantId;

Incorrect:

SELECT *
FROM support_tickets
WHERE id = :ticketId;

The application must not load foreign-tenant data and filter it afterward.

Cross-tenant response behavior

For tenant-facing resource lookups, a record belonging to another tenant must be indistinguishable from a nonexistent record. The application should return 404 Not Found, reducing identifier-based information disclosure.

7. RBAC model

Permissions represent atomic capabilities using a resource:action convention.

Examples:

user:create

user:read

user:update

user:assign-role

ticket:create

ticket:read-own

ticket:read-all

ticket:reply

support:ticket:read

support:ticket:reply

support:ticket:assign

support:ticket:add-internal-note

Roles have a scope:

SYSTEM: platform-wide roles with no tenant.

TENANT: roles owned by one tenant.

Role invariants:

A system role must have tenant_id = null.

A tenant role must have a non-null tenant_id.

A customer user may only receive roles from their own tenant.

A system user may only receive system-scoped roles.

User type alone never grants access.

Recommended initial roles:

System roles:

PLATFORM_ADMIN

SUPPORT_AGENT

PLATFORM_AUDITOR

Tenant roles:

TENANT_OWNER

TENANT_ADMIN

MANAGER

EMPLOYEE

8. Authentication and sessions

Authentication is session-backed.

Password hashes are stored separately from user profile data.

Access tokens are short-lived.

Refresh tokens are random, stored only as hashes, single-use, and rotated.

Refresh-token reuse revokes the token family or the entire session.

Revoked, expired, or inactive sessions cannot authorize requests.

Disabled, suspended, or deleted users cannot authenticate.

Customer authentication additionally requires an active tenant.

9. Support ticket domain

Each support ticket belongs to exactly one tenant and is created by a customer user from that tenant. Authorized system users can read, reply, assign, resolve, or close tickets according to explicit permissions.

Ticket visibility

Recommended version-one policy:

Ticket creator can read and reply to their own tickets.

Tenant administrators with ticket:read-all can read all tickets from their tenant.

Authorized system support users can access tickets across tenants.

Every system-user access to tenant tickets is auditable.

Ticket messages

Messages are immutable conversation records. They can be:

PUBLIC: visible to the tenant and authorized system users.

INTERNAL: visible only to authorized system users.

Customer-facing use cases never accept a visibility input, preventing customers from creating internal notes.

Ticket lifecycle

Statuses:

OPEN

IN_PROGRESS

WAITING_FOR_CUSTOMER

WAITING_FOR_SUPPORT

RESOLVED

CLOSED

Typical transitions:

OPEN -> IN_PROGRESS

IN_PROGRESS -> WAITING_FOR_CUSTOMER

WAITING_FOR_CUSTOMER -> WAITING_FOR_SUPPORT

WAITING_FOR_SUPPORT -> IN_PROGRESS

IN_PROGRESS -> RESOLVED

RESOLVED -> OPEN

RESOLVED -> CLOSED

Invalid transitions must fail in the domain layer.

Ticket priorities

LOW

NORMAL

HIGH

URGENT

Ticket categories

TECHNICAL

BILLING

ACCOUNT

FEATURE_REQUEST

SECURITY

OTHER

Attachments

Attachments are private objects referenced by storage keys. Downloads require authorization and should use short-lived signed URLs. File type, size, checksum, malware scanning, and filename handling must be controlled.

10. Core use cases

Tenant management

CreateTenant

GetTenant

ListTenants

ActivateTenant

SuspendTenant

DisableTenant

User management

CreateSystemUser

CreateCustomerUser

GetUser

ListUsers

UpdateUser

ActivateUser

SuspendUser

DisableUser

DeleteUser

Authentication

AuthenticateUser

RefreshSession

LogoutSession

LogoutAllSessions

ChangePassword

RequestPasswordReset

ResetPassword

RBAC

CreateRole

UpdateRole

DeleteRole

AssignRoleToUser

RemoveRoleFromUser

AssignPermissionToRole

RemovePermissionFromRole

GetEffectivePermissions

Tenant ticket operations

CreateTicket

GetTicket

ListMyTickets

ListTenantTickets

ReplyToTicket

CloseTicket

ReopenTicket

AddTicketAttachment

System support operations

ListSupportTickets

GetSupportTicket

ReplyAsSupport

AddInternalTicketNote

AssignTicket

UnassignTicket

ChangeTicketPriority

ChangeTicketStatus

ResolveTicket

CloseTicketAsSupport

11. Database design principles

UUID primary keys.

UTC timestamps.

Soft deletion only where business recovery or audit needs justify it.

Tenant-owned tables contain tenant_id.

Tenant-facing indexes begin with tenant_id where appropriate.

Uniqueness for tenant-owned business values uses composite constraints such as (tenant_id, code).

Refresh tokens store hashes, never raw token values.

Messages, assignment changes, and status changes preserve history.

System access to tenant information is written to the audit log.

12. Defense in depth

Tenant isolation is enforced at multiple levels:

Authentication resolves a trusted actor and tenant context.

Application use cases require an appropriate execution context.

Authorization policies verify permission and resource ownership.

Repositories require tenant-scoped methods.

Database queries include tenant predicates.

Composite indexes and foreign keys preserve ownership relationships.

Optional PostgreSQL Row-Level Security can be added later.

Automated tests exercise cross-tenant attack scenarios.

13. Required security tests

Customer user cannot authenticate without a tenant.

System user cannot be created with a tenant.

Customer user cannot receive a role from another tenant.

Customer user cannot fetch another tenant's ticket by ID.

Customer user cannot infer whether another tenant's ticket exists.

Tenant administrator only sees tickets from their tenant.

Regular customer only sees permitted tickets.

Customer cannot create an internal note.

System user without support permission cannot access tickets.

Support ticket access by a system user creates an audit record.

Internal messages are never returned by tenant endpoints.

Attachment download checks actor, ticket, tenant, and message visibility.

Refresh-token reuse revokes the session or token family.

14. Initial implementation order

Domain primitives: identifiers, email, timestamps, statuses, domain errors.

Tenant and user aggregates with type/tenant invariants.

Role, permission, and role-assignment rules.

Credentials, sessions, and refresh-token rotation.

Trusted execution contexts and authorization policies.

Tenant-aware repository ports.

Support ticket aggregate and state machine.

Ticket messages, assignments, attachments, and audit events.

Infrastructure adapters and database migrations.

HTTP delivery layer and end-to-end security tests.

15. Architectural decisions recorded

Multi-tenancy uses a shared database and shared schema with tenant_id columns.

Customer users belong to exactly one tenant in version one.

Emails are globally unique in version one.

Permissions are granted through roles; direct user permissions are excluded initially.

System users require explicit permissions for tenant access.

Tenant ID is derived from trusted authentication state.

Cross-tenant tenant-facing lookups return not found.

Tickets support public replies and internal system notes.

Ticket assignment and status history are retained.
