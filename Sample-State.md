```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "",
        imgUrl: "",
      },
      2: {
        id: 2,
        username: "",
        imgUrl: "",
      },
    },
    messages: {
      1: {
        id: 1, 
        body: "",
        sendeeId: 1,
        conversationId: 1,
      },
      2: {
        id: 2, 
        body: "",
        sendeeId: 1,
        conversationId: 2,
      },
    },
  },
  ui: {
     oading: true/false
  },
  errors: {
    login: ["Incorrect login credentials."],
    messageForm: ["Message body cannot be blank"],
  },
  session: {
    currentUser: {
      id: 1,
      username: "stitch626",
      imgUrl: "https://uploads.scratch.mit.edu/users/avatars/1361/0949.png",
    },
  },
}
```