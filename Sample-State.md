
```js
{
  entities: {
    tracks: {
      1: {
        id: 1,
        title: "song one",
        body: "these are the lyrics",
        author_id: 11,
        artist_id: 2,
        album_id: 2,
        likes: 12
      },
      2: {
        id: 2,
        title: "song two",
        body: "these are the lyrics",
        author_id: 25,
        artist_id: 4,
        album_id: 3,
        likes: 45,
        current_user_likes: true
      },
      3: {
        id: 3,
        title: "song three",
        body: "these are the lyrics",
        author_id: 25,
        artist_id: 12,
        album_id: 4,
        likes: 16,
        current_user_likes: true
      }
    },
    albums: {
      1: {
        id: 1,
        title: "Album one",
        author_id: 11,
        artist_id: 2,
        release_date: "datetime"
      },
      2: {
        id: 2,
        title: "Album two",
        author_id: 3,
        artist_id: 12,
        release_date: "datetime"
      },
      3: {
        id: 3,
        title: "Album three",
        author_id: 5,
        artist_id: 3,
        release_date: "datetime"
      }
    },
    artists: {
      1: {
        id: 1,
        title: "Artist one",
        author_id: 1
      },
      2: {
        id: 2,
        title: "Artist two",
        author_id: 33
      },
      3: {
        id: 3,
        title: "Artist three",
        author_id: 4
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    annotations: {
      3: {
        id: 3,
        author_id: 13,
        referent_id: 3,
        body: "this is an annotation",
        upvotes: 20
      },
      5: {
        id: 5,
        author_id: 1,
        referent_id: 2,
        body: "this is an annotation",
        upvotes: 67
      }
    },
    referents: {
      3: {
        id: 3,
        track_id: 1,
        fragment: "this is a referent text"
      },
      5: {
        id: 5,
        track_id: 3,
        fragment: "this is a referent text"
      }
    },
    comments: {
      3: {
        id: 3,
        author_id: 13,
        track_id: 3,
        body: "this is a comment",
        upvotes: 20
      },
      5: {
        id: 5,
        author_id: 1,
        track_id: 2,
        body: "this is a comment",
        upvotes: 67
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    trackForm: ["Track body cannot be blank"],
  },
  session: {
    id: 57,
    username: "blue_hawk",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}
```
