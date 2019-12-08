# schema.rb

### `users`

|   column name   | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | primary key               |
| `name`        | string    | not null |
| `email`           | string    | not null, unique, indexed |
| `birth_date`        | date    | not null |
| `gender`        | string    | not null |
| `session_token`   | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

### `playlists`

| column name   | data type | details           |
|---------------|-----------|-------------------|
| `id`            | integer   | primary key       |
| `playlist_name` | string    | not null, indexed |
| `description`   | text      |                   |
| `user_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

### `playlist songs`

| column name        | data type | details           |
|--------------------|-----------|-------------------|
| `id`                 | integer   | primary key       |
| `playlist_id`         | integer    | not null, indexed, foreign key |
| `song_id` | integer    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* Joins table connecting playlist to songs

### `likeable`

| column name        | data type | details           |
|--------------------|-----------|-------------------|
| `id`                 | integer   | primary key       |
| `user_id`         | integer    | not null, indexed, foreign key |
| `likeable_type`        | string    | not null |
| `likeable_id`        | integer    | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* TODO: Refactor to make 'likeable' polymorphism

### `follows`

| column name        | data type | details           |
|--------------------|-----------|-------------------|
| `id`                 | integer   | primary key       |
| `user_id`         | integer    | not null, indexed, foreign key |
| `artist_id` | integer    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

### `artists`

| column name        | data type | details           |
|--------------------|-----------|-------------------|
| `id`                 | integer   | primary key       |
| `artist_name`         | string    | not null, indexed |
| `biography`        | text      |                   |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


### `albums`

| column name        | data type | details           |
|--------------------|-----------|-------------------|
| `id`                 | integer   | primary key       |
| `album_name`         | string    | not null, indexed |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

### `songs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | primary key                    |
| `song_name`   | string    | not null, indexed              |
| `album_id`    | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## Bonus

### `artist memberships` 

|   column name   | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | primary key               |
| `artist_id`        | integer   | not null, indexed |
| `user_id`           | integer    | not null, unique, indexed |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |



