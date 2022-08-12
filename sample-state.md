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
    artists: {
      1: {
        id: 1,
        name: "Kanye West",
        birthYear: 1977,
        gender: "Male",
        label: "Def Jam Recordings",
        origin: "Chicago, Illinois, USA",
        website: "https://www.kanyewest.com",
        reviews: [2]
      },
      2: {
        id: 2,
        name: "Taylor Swift",
        birthYear: 1989,
        gender: "Female",
        label: "Republic Records",
        origin: "Pennsylvania, USA",
        website: "https://www.taylorswift.com",
        reviews: []
      }
    },
    albums: {
      1: {
        id: 1,
        title: "Yeezus",
        type: "album",
        releaseDate: "2013-06-18",
        trackCount: 10,
        label: "Def Jam Recordings, Roc-A-Fella Records",
        duration: "40 minutes 0 seconds",
        explicit: true,
        artist_id: 1,
        reviews: [1]
      },
      2: {
        id: 2,
        title: "1989",
        type: "album",
        releaseDate: "2014-10-27",
        trackCount: 13,
        label: "Big Machine Records",
        duration: "48 minutes 42 seconds",
        explicit: false,
        artist_id: 2,
        reviews: [0]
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
        title: "Kanye",
        description: "",
        ordered: false,
        listItems: [{id: 1, type: 'artist'}, {id: 1, type: 'album'}],
        authorId: 1,
      },
      2: {
        id: 2,
        title: "Taylor",
        description: "",
        ordered: false,
        listItems: [{id: 2, type: 'artist'}, {id: 2, type: 'album'}],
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
    commentForm: ["Comment cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```