# Database Schema

## `users`

| column name        | data type   | details                        |
| :----------------- | :---------: | :----------------------------- |
| `id`               | integer     | not null, primary key          |
| `username`         | string      | not null, indexed, unique      |
| `email`            | string      | not null, indexed, unique      |
| `description`      | string      |                                |
| `img_url`          | string      |                                |
| `password_digest`  | string      | not null                       |
| `session_token`    | string      | not null                       |
| `created_at`       | datetime    | not null                       |
| `updated_at`       | datetime    | not null                       |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `binges`

| column name        | data type   | details                        |
| :----------------- | :---------: | :----------------------------- |
| `id`               | integer     | not null, primary key          |
| `title`            | string      |                                |
| `description`      | text        |                                |
| `url`              | string      | not null                       |
| `link_url`         | string      | not null                       |
| `author_id`        | integer     | not null, indexed, foreign key |
| `created_at`       | datetime    | not null                       |
| `updated_at`       | datetime    | not null                       |

* `author_id` references `users`
* index on `author_id`

## `boards`

| column name        | data type   | details                        |
| :----------------- | :---------: | :----------------------------- |
| `id`               | integer     | not null, primary key          |
| `name`             | string      | not null, indexed              |
| `secret`           | boolean     | not null, default: false       |
| `user_id`          | integer     | not null, indexed, foreign key |
| `created_at`       | datetime    | not null                       |
| `updated_at`       | datetime    | not null                       |

* index on `:name`
* `user_id` references `users`
* index on `:user_id, unique: true`

## `bingings`

| column name        | data type   | details                        |
| :----------------- | :---------: | :----------------------------- |
| `id`               | integer     | not null, primary key          |
| `board_id`         | integer     | not null, indexed, foreign key |
| `binge_id`         | integer     | not null, indexed, foreign key |
| `created_at`       | datetime    | not null                       |
| `updated_at`       | datetime    | not null                       |

* `board_id` references `boards`
* `binge_id` references `binges`
* index on `[:binge_id, :board_id], unique: true`
* index on `:board_id, unique: true`

## `follows`

| column name        | data type   | details                        |
| :----------------- | :---------: | :----------------------------- |
| `id`               | integer     | not null, primary key          |
| `user_id`          | integer     | not null, indexed, foreign key |
| `follower_id`      | integer     | not null, indexed, foreign key |
| `created_at`       | datetime    | not null                       |
| `updated_at`       | datetime    | not null                       |

* `user_id` references `users`
* `follower_id` references `users`
* index on `[:follower_id, :user_id], unique: true`
* index on `:user_id, unique: true`














<!-- ## `collections`

| column name        | data type   | details                        |
| :----------------- | :---------: | :----------------------------- |
| `id`               | integer     | not null, primary key          |
| `category`         | string      | not null, indexed              |
| `board_id`         | integer     | not null, indexed, foreign key |
| `binge_id`         | integer     | not null, indexed, foreign key |
| `created_at`       | datetime    | not null                       |
| `updated_at`       | datetime    | not null                       |

* `board_id` references `boards`
* `binge_id` references `binges`
* index on `[:binge_id, :board_id], unique: true`
* index on `:board_id, unique: true` -->
