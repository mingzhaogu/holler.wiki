```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "lilo_pelekai",
        imageUrl: "https://freeclipartimage.com//storage/upload/lilo-and-stitch-clip-art/lilo-and-stitch-clip-art-7.gif",
      },
      2: {
        id: 2,
        username: "stitch626",
        imageUrl: "https://uploads.scratch.mit.edu/users/avatars/1361/0949.png",
      },
    },
    messages: {
      1: {
        id: 1, 
        body: "Yoo porma dissy!",
        senderId: 1,
        conversationId: 1,
      },
      2: {
        id: 2, 
        body: "I'm sorry I bit you... and pulled your hair... and punched you in the face...",
        senderId: 1,
        conversationId: 2,
      },
    },
    conversation: {
      1: {
        id: 1
        users: [1, 2]
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect login credentials."],
    messageForm: ["Message body cannot be blank"],
  },
  session: {
    currentUser: {
      id: 1,
      username: "stitch626",
      imageUrl: "https://uploads.scratch.mit.edu/users/avatars/1361/0949.png",
    },
  },
}
```