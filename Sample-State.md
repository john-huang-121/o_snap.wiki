Sample state:

    { 
      entities: {
           users: {
                 1: {
                   id:1,
                   username: 'user1'
                    },
                 2: {
                   id:2,
                   username: 'user2'
                    }
                    },
        pictures: {
                 1:{
                   id:1,
                   title: 'title1',
                   description: 'desc1',
                   userId: 2
                  },
                 2:{
                   id:2,
                   title: 'title2',
                   description: 'desc2',
                   userId: 4
                  }
                  },
      followers: {
                1:{
                  id: 1
                  userId: 1,
                  followerId: [2,6]
                 }
                2:{
                  id: 2
                  userId: 4,
                  followerId: [1,10]
                 }
          UI: {
            1: {
             loading: true,
             modal: false
               }
           errors: {
              login: ["Invalid Credentials"],
              signup: ["Make sure all the fields are filled out"],
                 },
        session: { 
              currentUserId: 19
                 }
               }
