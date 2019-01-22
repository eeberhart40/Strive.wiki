## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Dashboard` 
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/routes`
  + `RoutesIndex`
    + `RoutesIndexItem`
+ `/routes/new`
  + `RoutesForm`
+ `/routes/:routeId`
  + `RouteShow`
+ `/activities`
  + `ActivitiesIndex`
    + `ActivitiesIndexItem`
+ `/activities/new`
  + `ActivityForm` 
+ `/activities/:activityId`
  + `ActivityShow`
+ `/activities/:activityId/edit`
  + `ActivityForm`
+ `/athletes/:athleteId`
  + `ProfileComponent`
+ `/athletes/:athleteId/training_log`
  + `TrainingLog`