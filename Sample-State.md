{

    entities 
           {

    videos: { 
      1: {
        id: 1,
        title: "Birthday Songs",
        userId: 5,
      },
      2: {
        id: 2,
        title: "Yatube is fun!",
        userId: 6,
      },
    },
    users: {
      1: {
        id: 1,
        username: "ya_tub"       
      },
      2: {
        id: 2,
        username: "ya_ube"
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 7,
        }
    }
    comments: {
        1: {
           id: 1, 
           userId: 8,
        }
    }  
},
  ui:  {

    loading: true/false,

  },

  errors: {

    login: ["Incorrect username/password combination"],

    comments: ["Comment body cannot be blank"],

  },

  session: { currentUserId: 1 }

}