## Frontend Routes

Component organizational structure:

  * `Root`
    * `App`
      * `NavBar`
      * **`Main`**

Within the **`Main`** component are the following routes:

  * `/`
    * `Splash`
  * `/signin`
    * `SessionForm`
  * `/signup`
    * `SessionForm`
  * `/feed`
    * `WorkoutIndex`
      * `WorkoutIndexItem`
  * `/users/:userId`
    * `WorkoutIndex`
      * `WorkoutIndexItem`
    * `RouteIndex`
      * `RouteIndexItem`
  * `/routes/new`
    * `RoutesForm`
      * `RoutesMap`
  * `/routes/:routeId`
    * `RoutesShow`
      * `RoutesMap`
  * `/routes/:routeId/edit`
    * `RoutesForm`
      * `RoutesMap`
  * `/workouts/new`
    * `WorkoutsForm`
  * `/workouts/:workoutId`
    * `WorkoutsShow`
  * `/workouts/:workoutId/edit`
    * `WorkoutsForm`