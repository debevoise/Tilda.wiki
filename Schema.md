# schema.rb

### `users`

|   column name   | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | primary key               |
| `username`        | string    | not null |
| `email`           | string    | not null, unique, indexed |
| `session token`   | string    | not null, unique, indexed |
| `password digest` | string    | not null                  |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |

### `artist memberships`

|   column name   | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | primary key               |
| `artist id`        | integer   | not null, indexed |
| `user id`           | integer    | not null, unique, indexed |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |

Do I just make users artists through artist membership?? Not even have an artist table?

### `playlists`

| column name   | data type | details           |
|---------------|-----------|-------------------|
| `id`            | integer   | primary key       |
| `playlist name` | string    | not null, indexed |
| `description`   | text      |                   |
| `user id`       | integer   | not null, indexed, foreign key |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |

### `playlist songs`

| column name        | data type | details           |
|--------------------|-----------|-------------------|
| `id`                 | integer   | primary key       |
| `playlist id`         | integer    | not null, indexed, foreign key |
| `song id` | integer    | not null, indexed, foreign key |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |

* Joins table connecting playlist to songs

### `likes`

| column name        | data type | details           |
|--------------------|-----------|-------------------|
| `id`                 | integer   | primary key       |
| `user id`         | integer    | not null, indexed, foreign key |
| `song id` | integer    | not null, indexed, foreign key |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |

* TODO: Refactor to make 'likeable' polymorphism

### `follows`

| column name        | data type | details           |
|--------------------|-----------|-------------------|
| `id`                 | integer   | primary key       |
| `user id`         | integer    | not null, indexed, foreign key |
| `artist id` | integer    | not null, indexed, foreign key |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |


### `albums`

| column name        | data type | details           |
|--------------------|-----------|-------------------|
| `id`                 | integer   | primary key       |
| `album name`         | string    | not null, indexed |
| `album artwork link` | string    |                   |
| `description`        | text      |                   |
| `user id`            | integer   | not null, indexed, foreign key |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |

### `songs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | primary key                    |
| `song name`   | string    | not null, indexed              |
| `album id`    | integer   | not null, indexed, foreign key |
| `song file`   | text      | not null                       |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |






