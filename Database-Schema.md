# Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* Searchable

## `videos`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, indexed              |
| `description` | string    | not null, indexed, unique      |
| `user_id`     | integer   | not null, indexed, foreign key |
| `playlist_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* Consider tags for search
* Searchable

## `comments`

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `body`              | text      | not null                       |
| `parent_comment_id` | integer   | not null, indexed, foreign key |
| `user_id`           | integer   | not null, indexed, foreign key |
| `video_id`          | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

## `playlists`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `channel_id`  | integer   | not null, indexed, foreign key |

## `channels`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |

## `subscriptions`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `subscriber_id` | integer   | not null, indexed, foreign key |
| `channel_id`    | integer   | not null, indexed, foreign key |

## `messages`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, indexed              |
| `body`        | text      | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `receiver_id` | integer   | not null, indexed, foreign key |

## `vid_likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `video_id`    | integer   | not null, indexed, foreign key |

## `vid_dislikes`

| column name .  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `video_id`    | integer   | not null, indexed, foreign key |
* Mergeable with likes?

## `comment_likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `comment_id`  | integer   | not null, indexed, foreign key |

## `comment_dislikes`

| `column name` | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `comment_id`  | integer   | not null, indexed, foreign key |
* Mergeable with likes?