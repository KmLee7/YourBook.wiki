## PostgreSQL Database Schema

## Users

|      column name      | data type | details                   |
|-----------------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```first_name```      | string    | not null                  |
| ```last_name```       | string    | not null                  |
| ```email```           | string    | not null, indexed, unique |
| ```birthday```        | date      | not null                  |
| ```gender```          | string    | not null                  |
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null, indexed, unique |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |

* index on ``` email, unique: true ```
* index on ``` session_token, unique: true ```
* ```has_many posts```
* ```has_many likes```

## Posts

|   column name   | data type | details               |
|-----------------|-----------|-----------------------|
| ```id```        | integer   | not null, primary key |
| ```content```   | text      | not null              |
| ```author_id``` | integer   | not null, indexed     |
| ```created_at```| datetime  | not null              |
| ```updated_at```| datetime  | not null              |

* ``` user_id ``` references to ``` users ```
* indexed at ``` author_id ```
* ```belongs_to author```

## Likes

|    column name    | data type | details                   |
|-------------------|-----------|---------------------------|
| ```id```          | integer   | not null, primary key     |
| ```post_id```     | integer   | not null, indexed         |
| ```user_id```     | integer   | not null, indexed, unique |
| ```created_at```  | datetime  | not null                  |
| ```updated_at```  | datetime  | not null                  |

* ``` post_id ``` references to ``` posts```
* ``` user_id ``` references to ``` users ```
* indexed at ``` post_id ```
* indexed at ``` user_id ```
* ```belongs_to user```
* ```belongs_to post```

