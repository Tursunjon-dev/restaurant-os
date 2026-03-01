# Restaurant OS – System Requirements

---

# 1. User Roles

## Waiter

- Login
- Confirm orders via PIN
- View assigned tables
- Track order status

## Chef

- View station-specific orders
- Mark in_progress
- Mark ready

## Cashier

- View active orders
- Mark as paid (external payment)
- Manage shifts

## Manager

- View reports
- View analytics
- Override critical actions

## Developer (hidden role)

- Subscription enforcement
- System-level access
- License control

---

# 2. Functional Requirements

## QR Ordering

- Customer scans QR
- Browse menu
- Add items
- Add notes
- Submit order

## Order Confirmation

- Order enters pending_confirmation
- Waiter must confirm via PIN
- Prevent duplicate confirmation

## Kitchen Routing

- Items routed by kitchen_station
- Station-based filtering
- Print per station

## Payment

- External payment only
- Cashier marks as paid
- Payment logged

## Shift Management

- Open shift
- Close shift
- Cash variance report

---

# 3. Non-Functional Requirements

## Reliability

- No duplicate orders
- No duplicate prints
- Transaction-safe order creation

## Performance

- Support 100 concurrent active orders
- Response time < 300ms (API)

## Scalability

- Horizontal scaling ready
- Redis for distributed state

## Security

- JWT authentication
- PIN rate limit
- Audit logs
- Role isolation

## Observability

- Structured logs
- Health endpoint
- Error logging

---

# 4. Real-Time Requirements

- Real-time order updates
- Reconnect logic
- Acknowledged events
- Prevent lost updates

---

# 5. Hardware Awareness

System must handle:

- Printer offline
- WiFi drop
- Tablet reconnect
- Partial failures

---

# 6. Future Expansion

- Multi-tenant SaaS
- Feature flags per restaurant
- Delivery module
- Gamification module
- Subscription billing
- Offline hybrid mode

Architecture must not block these.
