## Frontend Routes
+ `/login`
+ `/signup`
+ `/users/:userId` OR `/conversations/:conversationId` - conversation
+ `/conversation/new` - new conversation


## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ ~~`GET /api/users/:id` OR~~ `/api/conversations/:conversationId`- conversation

   ~~`users` - { id: #, username: "", imgUrl: "" }  ~~
   `conversations` - { users: { JSON of all users in the conversation }, messages: { JSON of all messages in convo }}

### `conversation`
+ `POST /api/conversation` - new conversation

### `session`
+ `POST /api/session` - new session
+ `DELETE /api/session` - log out of session