Database Schema

## `Users`
| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `username` | string | not null |
| `email` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

+ index on username, unique: true
+ index on session_token, unique: true

## `Pictures`

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | string | not null |
| `user_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

+ user_id references users table
+ indexed on user_id

## `Follows`

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null |
| `follower_id` | integer | not null |

+ user_id and follower_id references users table
+ indexed on user_id
+ indexed on follower_id, unique: true
