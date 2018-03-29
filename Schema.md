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

## Visual Diagram
![DatabaseModel](https://i.imgur.com/sqslE6f.png)