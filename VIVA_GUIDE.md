# SwiftParcel Viva Guide

Explain these points from memory:

1. React Context stores customer, token and role; `ProtectedRoute` blocks access without a token.
2. `ParcelCard` is presentational and receives an `onCancel` callback.
3. Booking charge is derived in React for display and recomputed on the server for security.
4. `authGuard` verifies JWT, while `authorize` checks role.
5. `validateParcel` rejects malformed booking input before database calls.
6. Mongoose schemas define required fields, enums, uniqueness and references.
7. Cancellation is owner-only and accepted only for `booked`.
8. Status progression uses a FLOW array and permits only the next index.
9. NodeCache uses `hubs:all` with a 60-second TTL and hub updates invalidate it.
10. `EventEmitter` listeners run asynchronously; the HTTP response is not awaited for the two-second notification.
