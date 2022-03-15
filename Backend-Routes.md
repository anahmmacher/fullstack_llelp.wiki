## users
* GET /api/users - returns all the users
* GET /api/users/:id - returns a specific user
* POST /api/users - signs up a new user
## sessions
* POST /api/session - login
* DELETE /api/session - logout
## businesses
* GET /api/businesses - returns returns businesses
* GET /api/businesses/:id - returns a specific business
## reviews
* GET /api/businesses/:id/reviews - returns all the reviews for a business
* GET /api/reviews/:id - returns a specific review
* POST /api/businesses/:id/reviews - create a review
* PATCH /api/reviews/:id - update a review
* DELETE /api/reviews/:id - delete a review