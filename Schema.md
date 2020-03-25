## Users
| column_name   | data type     | details                 |
| ------------- | ------------- | ------------            |
| id            | integer       |  not null               |
| username	| string	|not null, indexed, unique|
| email	        | string	|not null, indexed, unique|
|password_digest| string	|  not null               |
| session_token	| string	|not null, indexed, unique|
| created_at    | datetime      | not null                |
| updated_at    | datetime      | not null                |


## Projects 
| column_name   | data type     | details                 |
| ------------- | ------------- | ------------            |
| id            | integer       |  not null               |
| title         | string        |  not null               |
| user_id       | integer       |  not null, indexed      |
| created_at    | datetime      |  not null               |
| updated_at    | datetime      |  not null               |


## Todos
| column_name   | data type     | details                 |
| ------------- | ------------- | ------------            |
| id            | integer       |  not null               |
| user_id       | integer       |  not null, indexed      |
| title         | string        |  not null               |
| done          | boolean       |  not null               |
| due           | date          |                         |
| priority      | string        |                         |
| created_at    | datetime      |  not null               |
| updated_at    | datetime      |  not null               |


## Comments
| column_name   | data type     | details                 |
| ------------- | ------------- | ------------            |
| id            | integer       |  not null               |
| todo_id       | integer       |  not null               |
| body          | string        |  not null               |
| created_at    | datetime      |  not null               |
| updated_at    | datetime      |  not null               |

##BONUS
## Subtodos ?
| column_name   | data type     | details                 |
| ------------- | ------------- | ------------            |
