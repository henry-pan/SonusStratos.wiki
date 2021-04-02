```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Xehryn"
      },
      2: {
        id: 2,
        username: "Henry"
      },
    },
    tracks: {
      1: {
        id: 1,
        title: "Salvation Through Obliteration",
        description: "Final boss theme of Gate of Providence!",
        plays: 246,
        uploaderId: 1,
        commentIds: [1, 2]
      }, 
      4: {
        id: 4,
        title: "Chaos Dreamer",
        description: "Final stage theme in Dreamshot Dissonance",
        plays: 177,
        uploaderId: 2,
        commentIds: []
      }
    },
    comments: {
      1: {
        id: 1,
        comment_body: "This boss battle was intense!",
        commenterId: 2,
        trackId: 1
      },
      2: {
        id: 2,
        commentBody: "As expected of the final boss!",
        commenterId: 1,
        trackId: 1
      }
    }
  },
  ui: {
    currentlyPlaying: 4,
    modalOpen: true/false,
    darkMode: true/false
  },
  errors: {
    login: ["Invalid username/password."],
    trackForm: ["Track title cannot be blank."]
  },
  session: { currentUser: 1 }
}
```