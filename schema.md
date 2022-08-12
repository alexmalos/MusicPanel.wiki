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

## `artists`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `bio`        | text      |                       |
| `birth_year` | string    |                       |
| `gender`     | string    |                       |
| `label`      | string    |                       |
| `origin`     | string    |                       |
| `website`    | string    |                       |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

+ `has_many reviews`
+ `has_many albums`

## `albums`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `title`        | string    | not null                       |
| `type`         | string    | not null                       |
| `release_date` | string    | not null                       |
| `track_count`  | integer   | not null                       |
| `label`        | string    | not null                       |
| `duration`     | string    | not null                       |
| `country`      | string    | not null                       |
| `explicit`     | boolean   | not null                       |
| `artist_id`    | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

+ `has_many reviews`
+ `has_many tracks`
+ `artist_id` references `artists`
+ index on `artist_id`
+ `belongs_to artist`

## `songs`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null                       |
| `artist_id`  | integer   | not null, indexed, foreign key |
| `album_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ `has_many reviews`
+ `artist_id` references `artists`
+ index on `artist_id`
+ `belongs_to artist`
+ `album_id` references `albums`
+ index on `album_id`
+ `belongs_to album`

## `reviews`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `rating`     | integer   | not null                       |
| `body`       | text      |                                |
| `item_type`  | string    | not null                       |
| `item_id`    | integer   | not null, indexed, foreign key |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`
+ `item_id` references `artists`, `albums`, or `songs`
+ index on `item_id`
+ `belongs_to item`

## `lists`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | text      |                                |
| `ordered`     | boolean   | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`
+ `has_many list_items`

## `comments`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `text`              | text      | not null                       |
| `parent_type`       | string    | not null                       |
| `parent_id`         | integer   | not null, indexed, foreign key |
| `parent_comment_id` | integer   | indexed, foreign key           |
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