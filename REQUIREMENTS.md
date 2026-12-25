# Loyalty Points Service: Product Requirements

> [!IMPORTANT]
> Code is written 100% by Rafis. AI never writes project code. AI acts only as product owner (for requirements) and strict tech lead reviewer (for code review and oral defense).

## 1. Business Context
This service is a multi-tenant loyalty points backend for e-commerce stores (inspired by Growave), built with NestJS and PostgreSQL. Multiple merchant stores use the service. Each customer has a separate points balance in each store.

## 2. Business Rules & Domain Invariants

### R1. Earning Points (Order Paid Event)
- A store sends an "order paid" webhook event with a unique event ID and an order amount.
- The customer earns 1 point for every whole currency unit (fractional parts are dropped).
- External systems may send the exact same event multiple times due to network retries.
- Points for a given event ID must be credited **at most once**.
- Every duplicate request must receive a consistent response.

### R2. Spending Points (Redemption)
- A customer redeems points for a discount.
- A customer's balance must **never** drop below zero.
- This rule must hold even when multiple redemption requests arrive at the exact same millisecond.
- If the balance is insufficient, the request must fail with a clear business error.
- The balance must remain unchanged after a failed request.

### R3. Audit History & Pagination
- Every balance change (earning or spending) must be recorded in an immutable history log.
- Each log entry records the reason, the delta amount, and the resulting balance.
- Customers and stores view history page by page.
- Pages must remain stable (no skipped or duplicated items) even when new history records are added while the user is browsing.

### R4. Tenant & Customer Isolation
- A customer can view and spend only their own points within a store.
- A store can access only its own customers.
- Requests for another store's or another customer's records must not leak whether those records exist.

### R5. Financial Consistency
- At any point in time, a customer's current balance must equal the exact sum of all their history log entries in that store.

## 3. Operational & Testing Requirements
- The entire service and its database must start locally with a single Docker Compose command.
- Automated E2E/integration tests must verify R1–R5, specifically proving:
  1. Sending the same "order paid" event multiple times credits points only once.
  2. Firing multiple concurrent redemption requests when the balance is only enough for one succeeds for exactly one request and rejects the rest, never producing a negative balance.

## 4. Definition of Done (DoD)
- All automated tests pass (Green Code).
- Deliberate Fault Injection: first demonstrate how concurrent requests break a naive implementation, then verify the fix under parallel load (`autocannon` or parallel test workers).
- 2-Minute Senior Oral Defense in Simple English: explain what fails under parallel requests or duplicate webhooks, how your design prevents it, and what trade-offs you chose.
