# HTML
* `GET /` `StaticPagesController#root

# API Endpoints

## `session`
* `POST /api/session` - log in - returns the current user information
* `DELETE /api/session` - log out

## `users`
* `POST /api/users` - sign up a new user
* `PATCH /api/users/:id` - edit a user (only if the `id` is the current user's)
