## HTML
* `GET` / - `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - user's profile and details of user's reservations, listings, and the reviews
* `PATCH /api/users/:id` - edit a current user
* `DELETE /api/users/:id` - deletes a current user account

### `session`
* `POST /api/session` - log in
* `DELETE api/session` - log out

### `listing`
* `GET /api/listings` - listing page
* `GET /api/listing/:id` - one specific listing
* `POST /api/listings` - creates a new listing
* `DELETE /api/listings/:id` - delete a listing
* `PATCH /api/listings/:id` - edit a listing

### `reviews`
* `GET /api/reviews/:id` - a retrieving a review
* `POST /api/reviews` - for creating a review
* `PATCH /api/reviews/:id` - for updating a review
* `DELETE /api/reviews/:id`-  for deleting a review

### `reservations`
* `POST /api/reservations` - create a reservation
* `DELETE /api/reservations/:id` - cancel a reservation
