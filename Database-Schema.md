## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed         |
| `name`            | string    | not null, indexed         |            
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `name'
+ index on 'email', unique: true
+ index on `session_token, unique: true`

## `activities`
| column name       | data type | details                       |
|:------------------|:---------:|:--------------------------    |
| `id`              | integer   | not null, primary key         |
| `user_id`         | float     | not null, indexed, foreign key| 
| `distance`        | float     | not null                      |        
| `elevation gain`  | integer   | not null                      |
| `total time`      | string    | not null                      |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ 'user_id' references 'users'
+ index on `user_id`

## `statistics`
| column name       | data type | details                       |
|:------------------|:---------:|:--------------------------    |
| `id`              | integer   | not null, primary key         |
| `user_id`         | integer   | not null, indexed, foreign key| 
| `AVG rides/week`  | integer   | not null,                     |
| `AVG miles/week`  | integer   | not null,                     |
| `AVG time/week`   | string    | not null,                     |
| `longestRide_id`  | integer   | not null, indexed, foreign key|
| `biggestClimb_id` | integer   | not null, indexed, foreign key| 

+ 'user_id' references 'users'
+ 'longestRide_id' references 'activities'
+ 'biggestClimb_id' references 'activities'
+ index on ':user_id, unique: true'
+ index on 'longestRide_id, unique: true'
+ index on 'biggestClimb_id, unique: true'