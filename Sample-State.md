```js script

{
    entities: {
        users: {
               1: {
                  id: 1,
                  username: "fbook",
                  email: "fbook@gmail.com",
                  birthday: 04/14/2022,
                  city: "md"
               },
        },

        posts: {
               1: {
                  id: 1,
                  body: "full stak project",
                  img_url: "./images/project_log.jpg",
                  post_id: 1,
                  user_id: 1
              },
        },

        comments: {
               1: {
                  id: 1,
                  body: "project design",
                  post_id: 2,
                  user_id: 1       
               },
        },

        likes: {
               1: {
                  id: 1,
                  like_type: 1,
                  like_id: 1,
                  user_id: 1
               },
        },

        friends: {
               1: {
                  id: 1,
                  friend_id: 2,
                  user_id: 1                
               },   
        },

        friend_requests: {
               1: {
                  id: 1,
                  approved: flase,
                  friend_request_id: 3,
                  user_id: 1
               },   
        }

    },

    ui: {
        loading: true/false,
        modal: true/false
    },


    errors: {
        login: ["Incorrect username/password "],
    },

    session: {
        currentUserId: 1
    }

}

```