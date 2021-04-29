Database Schema
`**users**`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| username                       | string    | not null,                 |
| email                          | string    | not null, indexed, unique |
| created_at                     | datetime  | not null                  |
| updated-at                     | datetime  | not null                  |
|                                |           |                           |

* index on `email, unique: true`

## `task`
| column name                       | data type | details               |
| --------------------------------- | --------- | --------------------- |
| id                                | integer   | not null, primary key |
| fetchThisTaskName                           | string    | not null              |
| userId                            | integer   | not null, foreign key |
| created_at                        | datetime  | not null              |
| updated-at                        | datetime  | not null              |
|                                   |           |                       |

* `userId` references `users` table

## `task detail`
| column name                                                     | data type | details               |
| --------------------------------------------------------------- | --------- | --------------------- |
| id                                                              | integer   | not null, primary key |
| detail                                                         | text    | not null              |
| userId                                                          | integer   | not null, foreign key |
| fetchThisTaskDetailId                                           | integer   | not null, foreign key |
| created_at                                                      | datetime  | not null              |
| updated-at                                                      | datetime  | not null              |
|                                                                 |           |                       |


* `userId` references `users` table
* `fetchThisTaskDetailId` references `fetchThisTaskDetails` table

## `task cost`
| column name                                                     | data type | details                        |
| --------------------------------------------------------------- | --------- | ------------------------------ |
| id                                                              | integer   | not null, primary key          |
| userId                                                          | integer   | not null, indexed, foreign key |
| fetchThisTaskId                                                 | integer   | indexed, foreign key           |
| fetchThisTaskDetailId                                           | integer   | indexed, foreign key           |
|                                                                 |           |                                |
| `userId` references `users` table                               |           |                                |
| `fetchThisTaskId` references `fetchThisTasks` table             |           |                                |
| `fetchThisTaskDetailId` references `fetchThisTaskDetails` table |           |                                |
| `fetchThisTaskCostId` references `fetchThisTaskCosts` table     |           |                                |


* `userId` references `users` table
* `fetchThisTaskId` references `fetchThisTasks` table
* `fetchThisTaskDetailId` references `fetchThisTaskDetails` table
* `fetchThisTaskCostId` references `fetchThisTaskCosts` table
* Unique index on `[userId, fetchThisTaskId]`
* Unique index on `[userId, fetchThisTaskDetailId]`
* Unique index on `[userId, fetchThisTaskCostId]`

