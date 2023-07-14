# Postgres Database Schema

` users table `

| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `username`        | string    | not null, indexed, unique |
| `id`              | integer   | not null, primary key     |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

