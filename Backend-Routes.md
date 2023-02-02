HTML
---
- `GET /` - `StaticPagesController#root`

API Endpoints
---
`users`
- `GET /api/users` - returns user information of displayed listing
- `POST /api/users` - signing up a user

`session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

`listings`
- `GET /api/listings` - returns relevant listings
- `GET /api/listings/:id` - returns a specific listing
- `POST /api/listings` - creates a listing
- `PATCH /api/listings/:id` - edits a specific listing
- `DELETE /api/listings/:id` - deletes a specific listing

`reservations`
- `GET /api/reservations` - returns relevant reservations
- `POST /api/reservations` - creates a new reservation
- `PATCH /api/reservations/:id` - updates a specific reservation
- `DELETE /api/reservations/:id` - deletes a specific reservation

`reviews`
- `GET /api/reviews` - returns relevant reviews
- `POST /api/reviews` - creates a new review
- `PATCH /api/reviews/:id` - updates a specific review
- `DELETE /api/reviews/:id` - deletes a specific review