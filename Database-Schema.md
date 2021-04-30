Database Schema
## `users`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| username                       | string    | not null,                 |
| hashedPassword                 | string    | not null,                 |
| email                          | string    | not null, indexed, unique |
| created_at                     | datetime  | not null                  |
| updated-at                     | datetime  | not null                  |
|                                |           |                           |
* index on `email, unique: true`

## `list`
| column name                       | data type | details               |
| --------------------------------- | --------- | --------------------- |
| id                                | integer   | not null, primary key |
| name                              | string    | not null              |
| userId                            | integer   | not null, foreign key |
| created_at                        | datetime  | not null              |
| updated-at                        | datetime  | not null              |
|                                   |           |                       |
* `userId` references `users` table

## `task`
| column name                       | data type | details               |
| --------------------------------- | --------- | --------------------- |
| id                                | integer   | not null, primary key |
| name                              | string    | not null              |
| description                       | string    | not null              |
| userId                            | integer   | not null, foreign key |
| listId                            | integer   | not null, foreign key |
| created_at                        | datetime  | not null              |
| updated-at                        | datetime  | not null              |
|                                   |           |                       |
* `userId` references `users` table. 'listId' referenced 'list' table.
