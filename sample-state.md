```
{
  entities: {
    users: {
      36: {
        id: 36,
        username: "bilbo-T-bagginz",
        authoredRoutesIds: [0, 311]
      },
      58: {
        id: 58,
        username: "robynBanx",
        authoredRoutesIds: []
      },
    },
    routes: {
      0: {
        id: 0,
        name: "There and Back Again in Time for Big Bang Theory Series 11 Season Finale",
        distance: 21.22,
        elevation: null,
        authorId: 36
      },
      311: {
        id: 311,
        name: "Sick jump at 3 mile mark",
        distance: 7.59,
        elevation: 410,
        authorId: 36
      }
    },
    workouts: {
      101: {
        id: 101
        date: 04-11-2019,
        type: cycling,
        time: 52:06,
        user_id: 36,
        route_id: 311
      },
      289: {
        id: 289
        date: 05-22-2019,
        type: running,
        time: null,
        user_id: 58,
        route_id: 0
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    signUp: ["Invalid username/password"],
    signIn: ["Incorrect username/password"],
    workoutFormError: ["Workout type and date cannot be left blank"],
    routeFormError: ["Route name cannot be left blank"]
  },
  session: { currentUserId: 36 }
}
```