## **users**
| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| id              | integer    | primary key, not null     |
| username        | string     | not null, indexed, unique |
| email           | email      | not null, indexed, unique |
| password_digest | string     | not null                  |
| session_token   | string     | not null, indexed, unique |
| created_at      | date, time | not null                  |
| updated_at      | date, time | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## **pins**
