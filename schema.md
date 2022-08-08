# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews`
+ `has_many lists`
+ `has_many comments`

## `reviews`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `rating`     | integer   | not null                       |
| `body`       | string    |                                |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`

## `lists`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    |                                |
| `ordered`     | boolean   | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`
+ `has_many list_elements`

## `comments`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `body`              | string    | not null                       |
| `parent_id`         | integer   | not null, indexed, foreign key |
| `parent_comment_id` | integer   | not null, indexed, foreign key |
| `author_id`         | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`
+ `parent_id` references `reviews` or `lists`
+ index on `parent_id`
+ `belongs_to parent`
+ `parent_comment_id` references `comments`
+ index on `parent_comment_id`
+ `belongs_to parent_comment`
+ `has_many replies`