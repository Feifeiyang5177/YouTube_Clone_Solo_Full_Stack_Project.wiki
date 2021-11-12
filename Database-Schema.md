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

- index on creator id.


# likes

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |  
| video_id    | integer   | not null, indexed, foreign key | 
| created_at  | date time | not null                       |  
| updated_at  | date time | not null                       | 
- user_id references users
- index on [:video_id], unique: true

// only logged in users can like and unlike videos.

# comments
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |  
| video_id    | integer   | not null, indexed, foreign key | 
| created_at  | date time | not null                       |  
| updated_at  | date time | not null                       | 
- user_id references users
- index on [:user_id], unique: true

// only logged in users can comment on videos.
