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
                 user_id: 2
               },
            2:{
                 id:2,
                 title: 'title2',
                 description: 'desc2',
                 user_id: 4
               }
               },

      followers: {
            1:{
                id: 1
                user_id: 1,
                follower_id: [2,6]
               }
            2:{
                id: 2
                user_id: 4,
                follower_id: [1,10]
               }
         errors: {
            login: ["Invalid Credentials"],
            signup: ["Make sure all the fields are filled out"],
               },
        session: { current_user_id: 19 }
