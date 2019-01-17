```js
{
  entities: {
    users: {
      13: {
        id: 13,
        name: "Bad Frank",
        email: "badfrank@gmail.com"
        activityIds: [4, 5],

      },
      40: {
        id: 40,
        name: "David Wood",
        email: "thaWOOD@gmail.com"
        activityIds: [7],
      }
    }
    activities: {
      4: {
        id: 4,
        userId: 13,
        type: mtn bike
        distance: 9.9 miles
        elevation gain: 1563 ft
        total time: 1 hr 23 mins
        description: "Stratham Hill w/digby. cold. rear tire not holding air."
      },
      7: {
        id: 7,
        userId: 40,
        type: trail run
        distance: 6.3 miles
        elevation gain: 342 ft
        total time: 53 mins
        description: "Huck's first trip to willowdale. dry trails"
      }

    }
    statistics: {
      1: {
        id: 1,
        user_id: 13
        AVG rides/week: 7
        AVG miles/week: 118
        AVG time/week: 15 hrs
        longestRide_id: 23
        biggestClimb_id: 45
      },
      2: {
        id: 2,
        user_id: 40
        AVG rides/week: 6
        AVG miles/week: 32
        AVG time/week: 7 hrs
        longestRide_id: 98
        biggestClimb_id: 56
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