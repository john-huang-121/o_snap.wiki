Database Schema

## `Users`
| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `Pictures`

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | string | not null |
| `user_id` | integer | not null, indexed, foreign_key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

+ user_id references users table
+ active_storage association for pictures

## `Follows`

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign_key|
| `follower_id` | integer | not null, indexed, unique, foreign_key |

+ user_id and follower_id references users table
+ index on [:user_id, :follower_id], unique: true