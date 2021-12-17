# HTML
* `GET /` `StaticPagesController#root

# API Endpoints

## `session`
* `POST /api/session` - log in - returns the current user information
* `DELETE /api/session` - log out

## `users`
* `POST /api/users` - sign up a new user and returns them as the current user
* `PATCH /api/users/:id` - edit a user (only if the `id` is the current user's)
* `GET /api/users/:id` - returns a user and their relevant information (servers they are in, friends they have, their dms)
* `DELETE /api/users/:id` - deletes the user if the user was the current user

## `servers`

* `POST /api/servers` - create a new server
* `GET /api/servers/:server_id` - returns all the information of a specific server (members/member roles, categories, channels)
* `PATCH /api/servers/:server_id` - edits the server information if the current user is the owner/admin of the server
* `DELETE /api/servers/:server_id` - deletes the server (all categories, channels, memberships, roles, etc)

## `categories`

* `POST /api/categories/:category_id` - creates a new category in the relevant server if the current user is a server admin
* `GET /api/categories/:category_id` - returns the category and all channels
* `PATCH /api/categories/:category_id` - edits the category information (name, channels) if the current user is a server admin
* `DELETE /api/categories/:category_id` - deletes the category if the current user is a server admin

## `channels`

* `POST /api/channels/:channel_id` - creates a new channel in the relevant category if the current user is a server admin
* `GET /api/channels/:channel_id` - returns the channel and all messages/reactions/media in that channel
* `PATCH /api/channels/:channel_id` - edit the channel name if the current user is a server admin
* `DELETE /api/channels/:channel_id` - delete the channel if the current user is a server admin

## `messages`

* `POST /api/messages/:message_id` - creates a new message in the relevant channel
* `GET /api/messages/:message_id` - returns the message and all reactions on the message
* `PATCH /api/messages/:message_id` - edit the message if the current user is the message creator
* `DELETE /api/messages/:message_id` - delete the message if the current user is the message creator

## `reactions`
* `POST /api/reactions/:reaction_id` - creates a new reaction on a message
* `DELETE /api/reactions/:reaction_id` - delete the reaction on a message if the current user id = `reactor_id`

## `roles`

## `friendships`

* `POST /api/friendships/:friendship_id` - creates a new friendship between two uses
* `DELETE /api/friendships/friendship_id` - delete the friendship the current user is in the relationship

