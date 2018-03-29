# Tables

## `users`
|column           |data type|details                      |
|-----------------|:-------:|-----------------------------|
|id               |integer  |not null, primary key        |
|username         |string   |not null, indexed, unique    |
|image_url        |string   |                             |
|password_digest  |string   |not null                     |
|session_token    |string   |not null, indexed, unique    |
|created_at       |datetime |not null                     |
|updated_at       |datetime |not null                     |

+ index on `username`, `unique: true`
+ index on `session_token`, `unique: true`


## `messages`
|column           |data type|details                      |
|-----------------|:-------:|-----------------------------|
|id               |integer  |not null, primary key        |
|sender_id        |integer  |not null, indexed, unique    |
|conversation_id  |integer  |not null, indexed, unique    |
|body             |body     |not null                     |
|created_at       |datetime |not null                     |
|updated_at       |datetime |not null                     |

+ index on `sender_id`, `unique: true`
+ index on `conversation_id`, `unique: true`


## `conversations`
|column           |data type|details                      |
|-----------------|:-------:|-----------------------------|
|id               |integer  |not null, primary key        |
|chat_name        |string   |                             |
|created_at       |datetime |not null                     |
|updated_at       |datetime |not null                     |
+ note to self: potentially add a 'most recent message timestamp' field for optimization?


## `convo_memberships`
|column           |data type|details                      |
|-----------------|:-------:|-----------------------------|
|id               |integer  |not null, primary key        |
|conversation_id  |integer  |not null, indexed, unique    |
|user_id          |integer  |not null, indexed, unique    |
|user_nickname    |string   |                             |
|created_at       |datetime |not null                     |
|updated_at       |datetime |not null                     |

+ index on `user_id` & `conversation_id, `unique: true`
+ index on `conversation_id`, `unique: true`

## Visual Diagram
+ note to self: is the Friendship Table necessary? should that be left as a bonus?
![DatabaseModel](https://i.imgur.com/sqslE6f.png)