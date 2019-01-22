## `athletes`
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
| `athlete_id`         | integer   | not null, indexed, foreign key| 
| `route type`      | string    | not null                      | 
| `distance`        | float     | not null                      |        
| `elevation`       | integer   | not null                      |
| `Est. Moving Time`| time      | not null                      |
| `route_data`      | ??        | not null                      |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `athlete_id, unique: true`

## `activities`
| column name       | data type | details                       |
|:------------------|:---------:|:--------------------------    |
| `id`              | integer   | not null, primary key         |
| `athlete_id`         | integer   | not null, indexed, foreign key| 
| `route_id`        | integer   | not null, indexed, foreign key| 
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ `athlete_id` references `athletes`
+ `route_id` references `routes`
+ index on `athlete_id`
+ index on `route_id`

## `activity Statistics`
| column name       | data type | details                       |
|:------------------|:---------:|:--------------------------    |
| `id`              | integer   | not null, primary key         |
| `athlete_id`         | integer   | not null, indexed, foreign key|
| `activity_id`     | integer   | not null, indexed, foreign key|
| `route_id`        | integer   | not null, indexed, foreign key|
| `title`           | string    | not null                      |
| `sport`           | string    | not null                      |
| `distance`        | float     | not null,                     |
| `elevation`       | integer   | not null                      | 
| `date`            | dateTime  | not null                      |
| `moving time hrs` | integer   | not null                      |   
| `moving time mins`| integer   | not null                      | 
| `moving time secs`| integer   | not null                      | 
| `suffer score`    | integer   |                               | 
| `description`     | string    |                               | 

+ `athlete_id` references `athletes`
+ `route_id` references `routes`
+ `activity_id` references `activities`
+ index on `athlete_id`
+ index on `route_id`
+ index on `activity_id`

## `training log`
| column name       | data type | details                       |
|:------------------|:---------:|:--------------------------    |
| `id`              | integer   | not null, primary key         |
| `athlete_id`         | integer   | not null, indexed, foreign key| 
| `total activities`| integer   | not null,                     |
| `total miles`     | float     | not null,                     |
| `longest_id`      | integer   | not null, indexed, foreign key|
| `biggestClimb_id` | integer   | not null, indexed, foreign key| 

+ `athlete_id` references `athletes`
+ `longest_id` references `activities`
+ `biggestClimb_id` references `activities`
+ index on `:athlete_id, unique: true`
+ index on `longestRide_id, unique: true`
+ index on `biggestClimb_id, unique: true`