``` js
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "YourBook is a clone of facebook",
        authorId: 7,
      },
      2: {
        id: 2,
        body: "do you have a YourBook",
        authorId: 8,
      },
      3: {
        id: 3,
        body: "Follow your friends on YourBook",
        authorId: 9,
      }
    },
    users: {
      7: {
        id: 7,
        username: "my_space",       
      },
      9: {
        id: 9,
        username: "my_book",
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 2,
           postId: 3
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username or password, please try again"],
    postForm: ["Post body cannot be blank"],
  },
  session: { currentUserId: 9 }
}
```