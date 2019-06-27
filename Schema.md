#  **Database Schema for Snoozer**

### `users`

***

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `league`

***
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |



### `users_team`

***
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| player_id       | integer   | not null, foreign key     |
| team_id         | integer   | not null, foreign key    |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


* index on `[player_id, team_id], unique: true`

### `teams`

***
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null                  |
| league_id       | integer   | not null, foreign key                  |
| user_id         | integer   | not null, foreign key                 | 
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |



### `players`

***
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
|id| integer| not null, primary|
|first_name|string|not null|
|last_name|string|not null|
|age|integer||
|height|integer||
|weight|integer||
|photo_url|string||
|position|string||
|team|string||
|experience|integer||
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


### `stats`

***
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| rushing_attempts | integer | |
| rushing_yards | integer | |
| rushing_average | integer | |
| rushing_long| integer| |
| rushing_touchdown | integer | |
| targets | integer | |
| receiving_yards | integer | |
| receiving_average | integer | |
| receiving_long | integer| |
| receiving_touchdown | integer | |
|player_id|integer|not null, foreign_key|
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
