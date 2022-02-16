# Schema

## `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
| `user_name`       | string        | not null                  |

- index on `email, session_token, unique: true`
- index on `username`
- `has_many videos`
- `has_many comments`

## `comments`

| **column name** | **data type** | **details**                            |
|-----------------|---------------|----------------------------------------|
| `id`            | integer       | not null, primary key                  |
| `body`          | string        | not null                               |
| `user_id`       | integer       | not null, indexed, unique, foreign key |
| `video_id`      | integer       | not null, indexed, unique, foreign key |
| `created_at`    | datetime      | not null                               |
| `updated_at`    | datetime      | not null                               |

- `user_id` references `users`
- `video_id` references `video`
- index on `user_id`
- index on `video_id`
- `belongs_to author`
- `belongs_to video`

## videos

| **column name** | **data type** | **details**                            |
|-----------------|---------------|----------------------------------------|
| `id`            | integer       | not null, primary key                  |
| `title`         | string        | not null                               |
| `description`   | string        | not null                               |
| `length`        | integer       | not null                               |
| `created_at`    | datetime      | not null                               |
| `updated_at`    | datetime      | not null                               |
| `user_id`       | integer       | not null, indexed, unique, foreign key |

- `user_id` references `users`
- index on `user_id`
- `belongs_to user`

## likes/dislikes

| **column name** | **data type** | **details**                            |
|-----------------|---------------|----------------------------------------|
| `id`            | integer       | not null, primary key                  |
| `user_id`       | integer       | not null, indexed, unique, foreign key |
| `video_id`      | integer       | not null, indexed, unique, foreign key |
| `updated_at`    | datetime      | not null                               |
| `created_at`    | datetime      | not null                               |

- `user_id` references `users`
- `video_id` references `videos`
- index on `user_id` and `video_id`
- `belongs_to user`