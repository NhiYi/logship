# Logship Security Specification (Phase 0 — Payload-First TDD)

## 1. Data Invariants
1. A `UserProfile` at `/users/{userId}` may only be created, read, or updated by the verified owner (`request.auth.uid == userId`) or an admin (`yyi000044@gmail.com`). Users cannot self-assign an `'admin'` role.
2. An `Order` at `/orders/{orderId}` contains PII (phones and addresses) and may only be read (`get`/`list`) by `customerId == request.auth.uid`, the assigned `driverId == request.auth.uid`, or an admin.
3. A `DispatchPoolItem` at `/dispatch_pool/{orderId}` exposes NO PII (only district names, weight, distance, fare) so verified drivers can list `status == 'searching'` items safely.
4. Accepting an order requires atomically updating both `/dispatch_pool/{orderId}` and `/orders/{orderId}` (enforced via `getAfter` / `existsAfter` where applicable and strict `affectedKeys().hasOnly(...)`).
5. Completed or cancelled orders (`status in ['completed', 'cancelled']`) cannot transition back to active states unless modified by an admin (customers may only attach a rating/feedback once upon completion).
6. All timestamps (`createdAt`, `updatedAt`) are validated strictly against `request.time`. All strings enforce `.size()` bounds and IDs enforce `^[a-zA-Z0-9_\-]+$`.

## 2. The "Dirty Dozen" Attack Payloads (Must Return PERMISSION_DENIED)
1. **Unauthenticated Order Create**: Creating `/orders/ord_1` without `request.auth`.
2. **Unverified Email Write**: Creating `/orders/ord_2` with `email_verified: false`.
3. **Identity Spoofing on Order**: Creating `/orders/ord_3` with `customerId: "victim_uid"` != `request.auth.uid`.
4. **Privilege Escalation on User Profile**: Creating `/users/{uid}` with `role: "admin"`.
5. **Shadow / Ghost Field Injection**: Updating `/orders/ord_1` with an extra undeclared field `isFreeOverride: true`.
6. **1MB ID Poisoning**: Creating `/orders/<1500-char-id>` violating `isValidId()`.
7. **Timestamp Forgery**: Creating `/orders/ord_4` with client-backdated `createdAt`.
8. **Cross-User PII Read (`get`)**: User B attempting `get(/orders/ord_belonging_to_A)` when not assigned as `driverId`.
9. **Blanket Order List Scraping**: User B running `list(/orders)` without a `where('customerId', '==', B)` or `where('driverId', '==', B)` filter.
10. **Terminal State Hijack**: Customer or driver trying to revert `status: 'completed'` back to `'searching'` or alter `fareVnd` after completion.
11. **Driver Hijacking Assigned Order**: Driver C trying to overwrite `driverId` on an order already matched to Driver B (`existing().driverId != ''`).
12. **Fake Station Score Overflow**: Creating `/stations/st_1` with `score: 999` or negative `dailyOrders: -10`.
