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

        videos: [1, 2],
        comments: [1, 2],
        channel: 1,
        subscriptions: [2],
        received_messages: [2],
        sent_messages: [1],
        vid_likes: [1],
        vid_dislikes: [3],
        comment_likes: [1, 2],
        comment_dislikes: [3],

        report_count: 0
      }
      2: {
        user_id: 2,
        username: 'coolboi777',
        email: 'c00boi777@gmail.com',
        img_url: "sdfsdf",
        password_digest: 'sdlfkjsdf',
        session_token: 'sdfklsjf',

        videos: [3],
        comments: [3],
        channel: 2,
        subscriptions: [1],
        received_messages: [1],
        sent_messages: [2],
        vid_likes: [1, 3],
        vid_dislikes: [2],
        comment_likes: [3, 2],
        comment_dislikes: [1],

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

        comments: [1],
        playlists: [1],
      }
    }
    comments: {
      1: {
        comment_id: 1
        body: "My first comment",

        user: 1,
        parent_comment: null,
        child_comments: [2, 3],

        likes_count: 2,
        dislikes_count: 1
      }
    }
    playlists: {
      1: {
        playlist_id: 1
        title: "hot mixtape v5",
        creator: 1,
        followers: [2, 3],
        videos: [1, 2, 3, 4, 5],
      }
    }
    channels: {
      1: {
        channel_id: 1
        name: "bcho's channel",
        user: 1,
        subscribers: [2, 3]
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
    messages (add this functionality later.): {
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