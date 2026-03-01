# Restaurant OS – Architecture Brief

## Vision

Restaurant OS is a production-grade Restaurant Management System designed for real-world restaurant environments.

This system must be:

- Reliable
- Scalable
- Hardware-aware
- SaaS-ready
- Modular

This is NOT a demo application.

---

## Core Principles

1. Reliability > Features
2. Every critical operation must be transaction-safe.
3. Prevent duplicate orders.
4. Maintain full order lifecycle history.
5. Idempotency required for order creation.
6. Role-based access control (RBAC).
7. Full audit logs.
8. Designed for unstable WiFi environments.
9. Future horizontal scalability.
10. Domain-driven modular architecture.

---

## System Layers

### 1. Core Domain

- Orders
- Tables
- Menu
- Users
- Payments
- Kitchen stations

### 2. Infrastructure

- PostgreSQL
- Redis
- Docker
- Logging
- Health checks

### 3. Real-time Layer

- Socket.IO
- Room-based architecture
- Event acknowledgment

### 4. Printer Service

- ESC/POS integration
- Retry logic
- Print queue
- Fallback to KDS

### 5. Feature Modules (Future)

- Delivery
- Gamification
- Advanced analytics
- Multi-tenant support

---

## Order Lifecycle

1. QR creates order (pending_confirmation)
2. Waiter confirms via PIN
3. Order splits by kitchen_station
4. Kitchen marks ready
5. Cashier marks paid (external)
6. Order closed

All transitions must be recorded.

---

## Architectural Constraints

- No business logic in controllers.
- Use service layer.
- Use transactions for multi-step operations.
- No direct DB calls from routes.
- Strict TypeScript.
- Proper indexing strategy.
- Modular folder structure.
- Environment-based configuration.
- Prepared for future multi-tenant refactor.

---

## Non-Goals (for now)

- Inventory management
- Payroll
- Accounting integration

System must be extensible for future modules.

---

## CTO Directive

When designing features:

- Consider hardware failures.
- Consider network drops.
- Consider concurrency.
- Consider race conditions.
- Consider scalability.
- Consider SaaS expansion.
