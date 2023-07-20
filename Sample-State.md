# Sample State
   ```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "asmaa",
                email: "asmaa@gmail.com",
                birthDate: "01-01-2020",
                pins: [1],
                savedPins: [1, 2],
                boards: [1],
                followers: [1, 2],
                followings: [1, 2]
            },
            2: {
                id: 2,
                username: "menal",
                email: "menal@gmail.com",
                birthDate: "01-01-1999",
                pins: [2], 
                boards: [2],
            },
            3: {
                id: 3,
                username: "ali",
                email: "ali@gmail.com",
                birthDate:"10-01-1998",
                pins: [3], 
                boards: [],
            }
        },
        pins: {
            1: {
                id: 1,
                title: "red sea",
                description: "the best place to visit", 
                userId: 1,
                boardId: 1, 
                
            },
            2: {
                id: 2,
                title: "dress",
                description: "red dress", 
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
                name: "family",
                description: "",
                public: true, 
                userId: 1,
                pinIds: [1]
            },
            2: {
                id: 2,
                name: "food",
                description: "",
                public: true, 
                userId: 2,
                pinIds: [2]
            }
        },
        follows: {
            1: {
                id: 1,
                follower_id: 1,
                following_id: 2
            },
            2: {
                id: 2,
                followerId: 2,
                followingId: 1
            },
            3: {
                id: 3,
                followerId: 3,
                followingId: 1
            },
            4: {
                id: 4,
                followerId: 3,
                followingId: 2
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