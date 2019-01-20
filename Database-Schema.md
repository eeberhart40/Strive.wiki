## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed         |
| `username`        | string    | not null, indexed         |            
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `routes`
| column name       | data type | details                       |
|:------------------|:---------:|:--------------------------    |
| `id`              | integer   | not null, primary key         |
| `activity_id`     | float     | not null, indexed, foreign key| 
| `distance`        | float     | not null                      |        
| `elevation`       | integer   | not null                      |
| `route_date`      | ??        | not null                      |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |


## `activities`
| column name       | data type | details                       |
|:------------------|:---------:|:--------------------------    |
| `id`              | integer   | not null, primary key         |
| `user_id`         | integer   | not null, indexed, foreign key| 
| `route_id`        | integer   | not null, indexed, foreign key| 
| `type`            | string    | not null                      |
| `total time hrs`  | integer   | not null                      |   
| `total time mins` | integer   | not null                      | 
| `total time secs` | integer   | not null                      |      
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ `user_id` references `users`
+ `route_id` references `routes`
+ index on `user_id`
+ index on `route_id`

## `User statistics`
| column name       | data type | details                       |
|:------------------|:---------:|:--------------------------    |
| `id`              | integer   | not null, primary key         |
| `user_id`         | integer   | not null, indexed, foreign key| 
| `total activities`| integer   | not null,                     |
| `total miles`     | integer   | not null,                     |
| `longest Ride_id` | integer   | not null, indexed, foreign key|
| `biggestClimb_id` | integer   | not null, indexed, foreign key| 

+ `user_id` references `users`
+ `longestRide_id` references `activities`
+ `biggestClimb_id` references `activities`
+ index on `:user_id, unique: true`
+ index on `longestRide_id, unique: true`
+ index on `biggestClimb_id, unique: true`