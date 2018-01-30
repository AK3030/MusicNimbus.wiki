```javascript
{
  entities: {
    tracks: {
      1: {
        id: 1,
        track_name: "Ghost in the Machine",
        artist_name: "The M Machine",
        audio: aws_url,
        album_cover: aws_url,
        author_id: 11,
        likes: 12,
        waveform: ???
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
    },
    2: {
        id: 2,
        track_name: "Luma",
        artist_name: "The M Machine",
        audio: aws_url,
        album_cover: aws_url,
        author_id: 11,
        likes: 5,
        waveform: ???
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
    },
    artist: {
      id: 43,
      username: "The M Machine"
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["comment body cannot be blank"],
  },
  session: {
    id: 57,
    username: "alex_kite",
  }
}
```