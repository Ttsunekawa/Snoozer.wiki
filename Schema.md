#  **Database Schema for Sleeper App**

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


### `users_team`

***
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| player_id       | integer   | not null, foreign key     |
| team_id         | integer   | not null, foreign key    |

* index on [player_id, team_id], unique: true

### `teams`

***
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null                  |
| league_id       | integer   | not null, foreign key                  |
| user_id         | integer   | not null, foreign key                 | 


### `players`

***
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
|id| integer| not null, primary|
|first_name|string|not null|
|last_name|string|not null|
|photo_url|string||
|position|string||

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