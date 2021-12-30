# Postgres Database Schema

## `users`
| **column name** | **data type** | **details** |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `phone_number` | string | indexed, unique, limit 11 |
| `username` | string | not null, indexed, unique, length: {minimum: 2, maximum: 32} |
| `user_avatar` | string | not null |
| `tag` | string | not null, limit: 5|
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email, unique: true`
* index on `username, unique: true`
* index on `session_token, unique: true`



## `servers`
| **column name** | **data type** | **details** |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `server_name` | string | not null |
| `type` | integer | not null, indexed |
| `server_avatar` | string | not null |
| `creator_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `creator_id`
* `creator_id` references `users`

## `categories`
| **column name** | **data type** | **details** |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `server_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `server_id`
* `server_id` references `servers`

## `channels`
| **column name** | **data type** | **details** |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `category_id` | integer | not null, foreign key, indexed |
| `name` | string | not null, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `category_id`
* `category_id` references `categories`


## `memberships`
| **column name** | **data type** | **details** |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `server_id` | integer | not null, foreign key, indexed |
| `user_id` | integer | not null, foreign key, indexed |
| `role_id` | integer | not null, foreign key, indexed |
| `created_at`| datetime | not null |
| `updated_at` | datetime | not null |

* index on `server_id`
* index on `user_id`
* index on `role_id`
* `server_id` references `servers`
* `user_id` references `users`
* `role_id` references `role`

## `roles`
| **column name** | **data type** | **details** |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `server_id` | integer | not null, indexed, foreign key |
| `name` | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `name`
* index on `server_id`
* `server_id` references `servers`

## `messages`
| **column name** | **data type** | **details** |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `channel_id` | integer | not null, indexed, foreign key |
| `author_id` | integer | not null, indexed, foreign key |
| `body` | text | not null |
| `reply` | boolean | not null |
| `replied_id` | integer | foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `server_id`
* index on `channel_id`
* index on `author_id`
* `server_id` references `servers`
* `channel_id` references `channels`
* `author_id` references `users`

## `reactions`
| **column name** | **data type** | **details** |
| :--- | --- | :--- |
| `id` | integer | not null, indexed |
| `message_id` | integer | not null, indexed, foreign key |
| `reactor_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `message_id`
* index on `reactor_id`
* `message_id` references `messages`
* `reactor_id` references `users`

## `friendships`
| **column name** | **data type** | **details** |
| :--- | --- | :--- |
| `id` | integer | not null, indexed |
| `user_id` | integer | not null, indexed, foreign key |
| `friend_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `user_id`
* index on `friend_id`
* `user_id` references `users`
* `friend_id` references `users`