# Database Schema

### `users`

| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `fname`           | string    | not null, indexed         |
| `lname`           | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `birthday`        | date      |                           |
| `gender`          | string    |                           |
| `bio`             | text      |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed,unique  |
| `create_at`       | datetime  | not null                  |
| `update_at`       | datetime  | not null                  |

* index on `email`, unique: true
* index on `session_token`, unique: true


## `posts`

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `image_id`    | integer   | not null                       |
| `user_id`     | integer   | not null, foreign key, indexed |
| `create_at`   | datetime  | not null                       |
| `update_at`   | datetime  | not null                       |

* index on `user_id`
* `user_id` is foreign key for the `users` table

## `comments`

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `post_id`     | integer   | not null, foreign key, indexed |
| `user_id`     | integer   | not null, foreign key, indexed |
| `create_at`   | datetime  | not null                       |
| `update_at`   | datetime  | not null                       |

* index on `post_id`
* index on  on `user_id`
* `post_id` is foreign key for the `posts` table   
* `user_id` is foreign key for the `users` table


## `likes`

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `like_type`   | string    |                                |
| `like_type`   | string    |                                |
| `like_id`     | integer   | not null, foreign key, indexed |
| `user_id`     | integer   | not null, foreign key, indexed |
| `create_at`   | datetime  | not null                       |
| `update_at`   | datetime  | not null                       |

* index on `like_id`
* `like_id` is foreign key for the `posts` and `comments` table   
* `user_id` is foreign key for the `users` table


## `friends`

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `friend_id`   | integer   | not null, foreign key, indexed |
| `user_id`     | integer   | not null, foreign key, indexed |
| `create_at`   | datetime  | not null                       |
| `update_at`   | datetime  | not null                       |

* index on `friend_id`
* index on `user_id`
* `friend_id` is foreign key for `users` table
* `user_id` is foreign key for `users` table

## `friend_requests`

| Column Name         | Data Type | Details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `approved`          | boolean   | not null                       |
| `friend_request_id` | integer   | not null, foreign key, indexed |
| `user_id`           | integer   | not null, foreign key, indexed |
| `create_at`         | datetime  | not null                       |
| `update_at`         | datetime  | not null                       |

* index on `friend_request_id`
* index on `user_id`
* `friend_request_id` is foreign key for `users` table
* `user_id` is foreign key for `users` table

