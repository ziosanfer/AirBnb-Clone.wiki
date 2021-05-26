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
| place_id    | number    | not null, indexed, foreign key |
| user_id     | number    | not null, indexed, foreign key |

* index on place_id
* index on user_id
* place_id references places
* user_id references users

## Places
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | number    | not null, primary key |
| title       | string    | not null              |
| body        | string    | not null              |

## Reservations
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | number    | not null, primary key          |
| place_id    | number    | not null, indexed, foreign key |
| user_id     | number    | not null, indexed, foreign key |

* index on place_id
* index on user_id
* place_id references places
* user_id references users
