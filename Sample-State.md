# Sample State
   ```javascript
{
      entities {
        users: {
         1: {
           id: 1,
           username: "asmaa",
           email: "asmaa@gmail.com",
           age: 27
           pins: [1],
           savedPins: [1, 2] 
           boards: [1],
           followers: [1, 2],
           followings: [1, 2]
       },
       2: {
           id: 2,
           username: "menal",
           email: "menal@gmail.com",
           age: 24,
           pinsId: [2], 
           boardsId: [2],
       },
       3: {
           id: 3,
           username: "ali",
           email: "ali@gmail.com",
           age: 32,
           pinsId: [3], 
           boardsId: [],
       }
    },
     pins: {
       1: {
           id: 1,
           title: "",
           description: "", 
           userId: 1,
           boardId: 1, 
           
       },
       2: {
           id: 2,
           title: "",
           description: "", 
           userId: 2,
           boardId: 2, 
           url: ""
       },
       3: {
           id: 3,
           title: "",
           description: "", 
           userId: 3,
           boardId: 3, 
           url: ""
       }
     },
     boards: {
        1: {
           id: 1,
           name: "",
           description: "",
           public: true, 
           userId: 1,
           pinsId: [1]
        },
        2: {
           id: 2,
           name: "",
           description: "",
           public: true, 
           userId: 2,
           pinsId: [2]
        }
     },
     follows: {
        1: {
           id: 1,
           follower_id: 1,
           following_id: 2
        },
        2: {
           id: 2
           follower_id: 2,
           following_id: 1
        },
        3: {
           id: 3
           follower_id: 3,
           following_id: 1
        },
        4: {
           id: 4
           follower_id: 3,
           following_id: 2
        }
     }
    },
ui: {
    loading: true/false,
    modalOpen: true/false
  },
  errors: {
    userErrors: ["Username/email or Password can't be blank"],
    sessionErrors: ["Invalid Username/email or Password "],
    pinErrors: ["Title can't be blank"],
    boardErrors: ["Name can't be blank"]
  }, 
     session: { currentUserId: 1 }
  
  }