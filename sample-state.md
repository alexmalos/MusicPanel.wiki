```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "demo",   
        displayName: "Demo User",
        bio: "demo bio",
        reviews: [1, 3],
        lists: [1],
        comments: [1]    
      },
      2: {
        id: 2,
        username: "alex",
        displayName: "Alex Malos",
        bio: "example bio",
        reviews: [2],
        lists: [2, 3],
        comments: [2]
      }
    },
    reviews: {
      1: {
        id: 1,
        rating: 8,
        body: "example review 1",
        itemType: "album",
        itemId: "1",
        authorId: 1,
      },
      2: {
        id: 2,
        rating: 4,
        body: "example review 2",
        itemType: "artist",
        itemId: "1",
        authorId: 2,
      },
      3: {
        id: 3,
        rating: 10,
        body: null,
        itemType: "song",
        itemId: "1",
        authorId: 1,
      }
    },
    lists: {
      1: {
        id: 1,
        title: "",
        description: "",
        ordered: false,
        listItems: [],
        authorId: 1,
      },
      2: {
        id: 2,
        title: "",
        description: "",
        ordered: false,
        listItems: [],
        authorId: 2,
      },
      3: {
        id: 3,
        title: "",
        description: "",
        ordered: false,
        listItems: [],
        authorId: 2,
      }
    },
    comments: {
        1: {
           id: 1,
           text: 'comment text',
           parentType: 'review',
           parentId: 2,
           authorId: 1
        },
        2: {
           id: 2,
           text: 'reply text',
           parentType: 'review',
           parentId: 2,
           parentCommentId: 1,
           authorId: 2
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Rating cannot be blank"],
    listForm: ["List title cannot be blank"],
    commentForm: ["Comment body cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```