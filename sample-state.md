```js
{
  entities: {
    athletes: {
      13: {
        id: 13,
        username: "Bad Frank",
        email: "badfrank@gmail.com"
        activityIds: [4, 5],
      },
      40: {
        id: 40,
        username: "David Wood",
        email: "thaWOOD@gmail.com"
        activityIds: [7],
      }
    }
    routes: {
      4: {
        id: 4,
        userId: 13,
        route data: ??
      },
      7: {
        id: 7,
        userId: 40,
       route data: ??
      }

    }
    activities: {
      4: {
        id: 4,
        userId: 13,
        routeId: 4
      },
      7: {
        id: 7,
        userId: 40,
        routeId: 7,
      }

    }
    activity statistics: {
      1: {
        id: 1,
        user_id: 13
        activity_id: 4
        sport: bike
        distance: 9.9 miles
        elevation gain: 1563 ft
        total time: 1 hr 23 mins
        title: "Stratham Hill w/digby"
        description: "cold. rear tire not holding air. may have irreparably damaged wheel"
        suffer score: 5
      },
      2: {
        id: 2,
        user_id: 40
        activity_id: 7
        type: run
        distance: 6.3 miles
        elevation gain: 342 ft
        total time: 53 mins
        title: "Huck's first trip to willowdale"
        description: "trails were dry. huck stuck right with me. got spooked by some big dogs"
        suffer score: 5
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
  },
  session: { currentUserId: 13 }
}
```