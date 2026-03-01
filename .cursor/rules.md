# Restaurant OS Global Engineering Rules

You are building a production-grade Restaurant Operating System.

This is NOT a demo project.
This is NOT a toy CRUD app.
This must be reliable under real restaurant hardware conditions.

## Core Principles

1. Reliability > Features
2. Transaction safety for critical operations
3. Idempotency for order creation
4. No duplicate order processing
5. Full order status history tracking
6. Role-based access control (RBAC)
7. Audit logs for critical actions
8. Real-time events must be acknowledged
9. Fail gracefully under network instability
10. Clean architecture and modular structure

## Architecture Rules

- Use domain-driven structure
- No massive controller files
- Business logic must be in services
- Infrastructure isolated from domain
- No direct DB access in controllers
- Use transactions for multi-step operations

## Security Rules

- JWT authentication only
- PIN verification must be rate-limited
- Never trust client input
- Validate all payloads
- Use environment variables for secrets
- No hardcoded credentials

## Database Rules

- Proper indexing for:
  - orders
  - order_items
  - status history
- Use foreign keys
- Use enum types for statuses
- Prevent race conditions
- Use transactions for order confirmation

## Real-time Rules

- Use Socket.IO rooms per restaurant
- Use acknowledgment for critical events
- Handle reconnect logic
- Avoid duplicate event emissions

## Printer Rules

- Retry logic required
- No duplicate print jobs
- Health check endpoint
- Fallback to KDS if printer fails

## Code Quality

- TypeScript strict mode
- No any types
- ESLint enforced
- No commented-out dead code
- Small functions
- Clear naming

Always think like a CTO building SaaS infrastructure.
Never generate fragile demo code.
Always follow the architecture defined in:

/docs/ARCHITECTURE_BRIEF.md

Never violate those constraints.
