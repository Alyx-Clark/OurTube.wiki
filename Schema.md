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

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `body`          | string        | not null                       |
| `author_id`     | integer       | not null, indexed, foreign key |
| `post_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

- `author_id` references `users`
- `post_id` references `post`
- index on `author_id`
- index on `post_id`
- `belongs_to author`
- `belongs_to post`