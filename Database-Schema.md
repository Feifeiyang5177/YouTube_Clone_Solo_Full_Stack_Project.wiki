# users

| column name     | data type | details                    |   
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |   
| username        | string    | not null, indexed, unique  |  
| email           | string    | not null, indexed, unique  |  
| password_digest | string    | not null                   |   
| session_token   | string    | not null, indexed, unique  |   
| created_at      | date time | not null                   |   
| updated_at      | date time | not null                   |

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true

# videos

| column name     | data type | details                    |   
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |   
| title           | string    | not null                   |  
| description     | text      | not null                   |  
| creator_id      | integer   | not null, foreign key      |    
| created_at      | date time | not null                   |   
| updated_at      | date time | not null                   |
| view_count      | integer   | not null     |    
- index on creator id.

