## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id `             | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `routes`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `name`           | string    | not null, indexed         |
| `type`           | string    | not null, unique          |
| `distance`       | integer   | not null                  |
| `elevation_gain` | integer   |                           |
| `author_id`      | integer   | not null, indexed         |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |
* index on `[:name, :user_id], unique: true`
* index on `author_id`

## `stats`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `time`           | time      |                           |
| `user_id`        | integer   | not null, indexed         |
| `route_id`       | integer   | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |
* index on `user_id`
* index on `route_id, unique: true`