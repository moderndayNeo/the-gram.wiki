# Backend Routes

## HTML

** `GET /` `StaticPagesController#root`

## API Endpoints

###`users`
* `GET /api/users` - returns the information for all users
* `POST /api/users` - sign up
* `PUT /api/users/:id` - update a user's information
* `DELETE /api/users/:id` - delete a user account

###`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

