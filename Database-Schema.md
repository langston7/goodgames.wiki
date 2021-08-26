![DB Schema](https://cdn.discordapp.com/attachments/876969050750738462/880479756032823306/unknown.png)

## `Games`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, unique          |
| description | string    | not null                  |
| developer   | string    | not null                  |
| releaseDate | datetime  | not null                  |
| rating      | numeric   |                           |
| shelfStatus | string    |                           |
| createdAt   | datetime  | not null                  |
| updatedAt   | datetime  | not null                  |

## `GamesToGameShelves`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| gameShelfId | integer   | not null                  |
| gameId      | integer   | not null                  |
| createdAt   | datetime  | not null                  |
| updatedAt   | datetime  | not null                  |


* `gameShelfId` references `GameShelves` table
* `gameId` references `Games` table

## `GameShelves`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null                  |
| userId      | integer   | not null                  |
| createdAt   | datetime  | not null                  |
| updatedAt   | datetime  | not null                  |

* `userId` references `Users` table

## `Users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userName       | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| firstName      | string    | not null                  |
| lastName       | string    | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

## `Reviews`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| content        | text      |                           |
| gameId         | integer   | not null                  |
| userId         | integer   | not null                  |
| rating         | integer   | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

* `gameId` references `Games` table
* `userId` references `Users` table