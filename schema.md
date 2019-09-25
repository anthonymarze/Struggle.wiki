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
| `distance`       | integer   | not null                  |
| `elevation`      | integer   |                           |
| `author_id`      | integer   | not null, indexed         |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |
* index on `[:name, :user_id], unique: true`
* index on `author_id` which references `users`

## `workouts`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| date        | date      | not null, indexed         |
| type        | string    | not null                  |
| time        | time      |                           |
| user_id     | integer   | not null, indexed         |
| route_id    | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on `date`
* index on `user_id` which references `user`
* index on `route_id, unique: true` which references `route`
* through `route_id` to get `distance` and `elevation`

**Stats are queried and synthesized from a user's `workout` data**