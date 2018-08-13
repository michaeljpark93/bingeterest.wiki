# Sample State

``` js
{
  entities: {
    binges: {
      12: {
        id: 12,
        title: "nom nom nom",
        description: "bingeful oozing goodness",
        url: "https://tumblr.com/",
        link_url: "https://78.media.tumblr.com/ae5f8a2e91a4ba702036b83d5d572d1e/tumblr_p4nocpOfWQ1rulhlao1_500.jpg",
        author_id: 1
      }
    },
    users: {
      1: {
        id: 1,
        username: "michaelpark123",
        email: "michaeljpark@bingeterst.com"
        description: "Binge master",
        image_url: "/app/assets/images/michael.png",
      }
    },
    boards: {
      15: {
        id: 15,
        name: "Sweet Treats",
        secret: false,
        user_id: 1,
      }
    },
    bingings: {
      3: {
        id: 3,
        board_id: 1,
        binge_id: 12
      }
    },
    followers: {
      2: {
        id: 2,
        user_id: 5,
        follower_id: 4
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: [],
    binges: [],
    boards: []
  },
  session: { currentUserId: 1 }
}
```
