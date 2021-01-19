## **users**
| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| id              | integer    | primary key, not null     |
| username        | string     | not null, indexed, unique |
| first_name      | string     | not null                  |
| last_name       | string     | not null                  |
| email           | email      | not null, indexed, unique |
| password_digest | string     | not null                  |
| session_token   | string     | not null, indexed, unique |
| created_at      | date, time | not null                  |
| updated_at      | date, time | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## **pins**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title.      | string    | not null                       |
| body        | string    | not null                       |
| board_id    | integer   | not null, indexed, foreign key |
| pinner_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* creator_id references users
* pinner_id references users
* index on creator_id
* index on pinner_id

## **boards**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on user_id


## **board-pins**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| board_id    | integer   | not null, indexed, foreign key |
| pin_id      | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


