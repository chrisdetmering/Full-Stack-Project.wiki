
## Tasks

| column_name   | data type     | details                 |
| ------------- | ------------- | ------------            |
| id            | integer       |  not null               |
| title         | string        |  not null               |
| body          | string        |  not null               |
| done          | boolean       |  not null               |
| user_id       | integer       |  not null, indexed      |
| list_id       | integer       |  indexed                |
| due           | date          |                         |
| estimate      | Bigint        |                         |
| location_id   | integer       |  indexed                |
| created_at    | datetime      | not null                |
| updated_at    | datetime      | not null                |

## Users

| column_name   | data type     | details                 |
| ------------- | ------------- | ------------            |
| id            | integer       |  not null               |
| username	| string	|not null, indexed, unique|
| email	        | string	|not null, indexed, unique|
| done          | boolean       |  not null               |
|password_digest| string	|  not null               |
| session_token	| string	|not null, indexed, unique|
| created_at    | datetime      | not null                |
| updated_at    | datetime      | not null                |


## Location

| column_name   | data type     | details                 |
| ------------- | ------------- | ------------            |
| id            | integer       |  not null               |
| user_id       | integer       |  not null               |
| name          | string        |  not null               |
| address       | text          |  not null               |
| created_at    | datetime      |  not null               |
| updated_at    | datetime      |  not null               |

## Lists

| column_name   | data type     | details                 |
| ------------- | ------------- | ------------            |
| id            | integer       |  not null               |
| user_id       | integer       |  not null               |
| name          | string        |  not null               |
| created_at    | datetime      |  not null               |
| updated_at    | datetime      |  not null               |

## Tags

| column_name   | data type     | details                 |
| ------------- | ------------- | ------------            |
| id            | integer       |  not null               |
| user_id       | integer       |  not null               |
| name          | string        |  not null               |
| created_at    | datetime      |  not null               |
| updated_at    | datetime      |  not null               |