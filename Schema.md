# schema.rb

### `users`

|   column name   | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | primary key               |
| `username`        | string    | not null, unique, indexed |
| `email`           | string    | not null, unique, indexed |
| `session token`   | string    | not null, unique, indexed |
| `password digest` | string    | not null                  |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |

### `playlists`

| column name   | data type | details           |
|---------------|-----------|-------------------|
| id            | integer   | primary key       |
| playlist name | string    | not null, indexed |
| description   | text      |                   |
| user id       | integer   | not null, indexed |

### `albums`

| column name        | data type | details           |
|--------------------|-----------|-------------------|
| id                 | integer   | primary key       |
| album name         | string    | not null, indexed |
| album artwork link | string    |                   |
| description        | text      |                   |
| user id            | integer   | not null, indexed |

### `songs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary key                    |
| song name   | string    | not null, indexed              |
| album id    | integer   | not null, indexed, foreign key |
| song file   | text      | not null                       |






