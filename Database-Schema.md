Database Schema

**users**
| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| firstName                       | string    | not null,                 |
| lastName                  | string    | not null,                 |
| email                          | string    | not null, indexed, unique |
| created_at                     | datetime  | not null                  |
| updated-at                     | datetime  | not null                  |

-join on the userId foreign key-

**password**            

| column name                       | data type | details               |
| --------------------------------- | --------- | --------------------- |
| id                                | integer   | not null, primary key |
| hashedPassword                          | string    | not null              |
| userId                            | integer   | not null, foreign key |
| created_at                        | datetime  | not null              |
| updated-at                        | datetime  | not null              |
