## Users
| **column name**    | **data type** | **details**                 |
|-----------------|-----------|---------------------------|
| id              | number    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Likes
| **column name** | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| id          | number    | not null, primary key          |
| house_id    | number    | not null, indexed, foreign key |
| user_id     | number    | not null, indexed, foreign key |

* index on house_id
* index on user_id
* house_id references houses
* user_id references users