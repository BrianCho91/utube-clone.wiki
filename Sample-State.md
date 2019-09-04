```
{
  entities: {
    users: {
      1: {
        user_id: 1,
        username: 'bcho',
        email: 'bcho@gmail.com',
        img_url: "sdfsdf",
        password_digest: 'sdlfkjsdf',
        session_token: 'sdfklsjf',

        report_count: 0
      }
      2: {
        user_id: 2,
        username: 'coolboi777',
        email: 'c00boi777@gmail.com',
        img_url: "sdfsdf",
        password_digest: 'sdlfkjsdf',
        session_token: 'sdfklsjf',

        report_count: 40
      }
    }
    videos: {
      1: {
        video_id: 1,
        user_id: 1,
        channel_id: 1,

        title: "bcho's first video",
        description: "LOL so cool!",
        url: "video_url",

        likes_count: 2,
        dislikes_count: 1,

        playlist_id: 1

      }
    }
    comments: {
      1: {
        comment_id: 1
        body: "My first comment",

        user: 1,
        parent_comment: null,
       
        likes_count: 2,
        dislikes_count: 1
      }
    }
    playlists: {
      1: {
        playlist_id: 1
        title: "hot mixtape v5",
        creator: 1
        
        or
        
        playlist_id: 1
        user_id: 1,
        ord?

      }
    }
    channels: {
      1: {
        channel_id: 1
        name: "bcho's channel",
        user: 1

      }
    }
    subscriptions: {
      1: {
        subscription_id: 1,
        channel_id: 1,
        follower: 1,
        following: 2
      }
    }
    messages(?revisit): {
      1: {
        message_id: 1
        title: "Yo what's up?!",
        body: "You should sleep soon!",
        author: 2,
        receiver: 1
      }
    }
    vid_likes: {
      1: {
        like_id: 1,
        user_id: 1,
        video_id: 1
      }
    }
    vid_dislikes: {
      1: {
        dislike_id: 1,
        user_id: 1,
        video_id: 2
      }
    }
    comment_likes: {
      1: {
        like_id: 1,
        user_id: 1,
        comment_id: 2
      }
    }
    comment_dislikes: {
      1: {
        dislike_id: 1,
        user_id: 2,
        comment_id: 1
      }
    }
  }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    video: ["Video title, url cannot be blank"],
    comment: ["comment body cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```