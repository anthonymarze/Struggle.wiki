## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - gets user information needed to display proper feed and update proper workouts
* `POST /api/users` - signs up a user

### `session`
* `POST /api/session` - signs in user
* `DELETE /api/session` - signs out user

### `routes`
* `GET /api/routes` - gets an array of all routes relating to the defined parameters
* `GET /api/routes/:id` - gets a route by its id number
* `POST /api/routes` - creates a new route
* `PATCH /api/routes/:id` - edits an existing route
* `DELETE /api/routes/:id` - deletes an existing route by its id number

### `workouts`
* `GET /api/workouts` - gets an array of all workouts relating to the defined parameters and current user
* `GET /api/workouts/:id` - gets a workout by its id number
* `POST /api/workouts` - creates a new workout
* `PATCH /api/workouts/:id` - edits an existing workout
* `DELETE /api/workouts/:id` - deletes an existing workout by its id number