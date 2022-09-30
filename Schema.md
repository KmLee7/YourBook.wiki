## PostgreSQL Database Schema

## Users
``` ruby
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| birthday        | date      | not null                  |
| gender          | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
```

* ``` ruby index on email, unique: true ```
* ``` ruby index on session_token, unique: true ```


## Posts

``` ruby
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | text      | not null              |
| user_id     | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
```
* ``` ruby user_id is a foreign key ```
* ``` ruby indexed at user_id ```


## Likes

``` ruby
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| post_id     | integer   | not null, indexed         |
| user_id     | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
```

* ``` ruby post_id is a foreign key ```
* ``` ruby user_id is a foreign key ```
* ``` ruby indexed at post_id ```
* ``` ruby indexed at user_id ```

