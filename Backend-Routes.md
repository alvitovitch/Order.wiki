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

* `POST /api/roles/:role_id` - creates a new role for a relevant server
* `GET /api/roles/:role_id` - get the details on a specific role if the current user belongs to the server
* `PATCH /api/roles/:role_id` - edit the role if the current user is a server admin
* `DELETE /api/roles/:role_id` - delete the role if the current user is a server admin


## `memberships`

* `POST /api/membership/:membership_id` - creates a new membership for a relevant server and user
* `GET /api/membership/:membership_id` - get the details on a specific membership if the current user belongs to the server and is either an admin or the member in question
* `PATCH /api/membership/:membership_id` - edit the membership if the current user is a server admin
* `DELETE /api/membership/:membership_id` - delete the membership if the current user is a server admin or is the member in question



## `friendships`

* `POST /api/friendships/:friendship_id` - creates a new friendship between two uses
* `DELETE /api/friendships/friendship_id` - delete the friendship the current user is in the relationship

