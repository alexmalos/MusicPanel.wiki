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
        reviews: [2],
        albums: [1]
      },
      2: {
        id: 2,
        name: "Taylor Swift",
        birthYear: 1989,
        gender: "Female",
        label: "Republic Records",
        origin: "Pennsylvania, USA",
        website: "https://www.taylorswift.com",
        reviews: [],
        albums: [2]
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
        artistId: 1,
        reviews: [1],
        tracks: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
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
        artistId: 2,
        reviews: [],
        tracks: [11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23]
      }
    },
    songs: {
      1: {
        id: 1,
        title: "On Sight",
        trackNumber: 1,
        artistId: 1,
        albumId: 1,
        reviews: [3]
      },
      2: {
        id: 2,
        title: "Black Skinhead",
        trackNumber: 2,
        artistId: 1,
        albumId: 1,
        reviews: []
      },
      3: {
        id: 3,
        title: "I Am a God",
        trackNumber: 3,
        artistId: 1,
        albumId: 1,
        reviews: []
      },
      4: {
        id: 4,
        title: "New Slaves",
        trackNumber: 4,
        artistId: 1,
        albumId: 1,
        reviews: []
      },
      5: {
        id: 5,
        title: "Hold My Liquor",
        trackNumber: 5,
        artistId: 1,
        albumId: 1,
        reviews: []
      },
      6: {
        id: 6,
        title: "I'm In It",
        trackNumber: 6,
        artistId: 1,
        albumId: 1,
        reviews: []
      },
      7: {
        id: 7,
        title: "Blood On The Leaves",
        trackNumber: 7,
        artistId: 1,
        albumId: 1,
        reviews: []
      },
      8: {
        id: 8,
        title: "Guilt Trip",
        trackNumber: 8,
        artistId: 1,
        albumId: 1,
        reviews: []
      },
      9: {
        id: 9,
        title: "Send It Up",
        trackNumber: 9,
        artistId: 1,
        albumId: 1,
        reviews: []
      },
      10: {
        id: 10,
        title: "Bound 2",
        trackNumber: 10,
        artistId: 1,
        albumId: 1,
        reviews: []
      },
      11: {
        id: 11,
        title: "Welcome to New York",
        trackNumber: 1,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      12: {
        id: 12,
        title: "Blank Space",
        trackNumber: 2,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      13: {
        id: 13,
        title: "Style",
        trackNumber: 3,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      14: {
        id: 14,
        title: "Out of the Woods",
        trackNumber: 4,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      15: {
        id: 15,
        title: "All You Had to Do Was Stay",
        trackNumber: 5,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      16: {
        id: 16,
        title: "Shake It Off",
        trackNumber: 6,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      17: {
        id: 17,
        title: "I Wish You Would",
        trackNumber: 7,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      18: {
        id: 18,
        title: "Bad Blood",
        trackNumber: 8,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      19: {
        id: 19,
        title: "Wildest Dreams",
        trackNumber: 9,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      20: {
        id: 20,
        title: "How You Get the Girl",
        trackNumber: 10,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      21: {
        id: 21,
        title: "This Love",
        trackNumber: 11,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      22: {
        id: 22,
        title: "I Know Places",
        trackNumber: 12,
        artistId: 2,
        albumId: 2,
        reviews: []
      },
      23: {
        id: 23,
        title: "Clean",
        trackNumber: 13,
        artistId: 2,
        albumId: 2,
        reviews: []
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
        description: "best Kanye songs",
        ordered: false,
        listItems: [{id: 4, type: 'song'}, {id: 8, type: 'song'}, {id: 10, type: 'song'}, {id: 5, type: 'song'}, {id: 3, type: 'song'}],
        authorId: 1
      },
      2: {
        id: 2,
        title: "Taylor",
        description: "best Taylor songs",
        ordered: false,
        listItems: [{id: 19, type: 'song'}, {id: 14, type: 'song'}, {id: 22, type: 'song'}, {id: 15, type: 'song'}],
        authorId: 2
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