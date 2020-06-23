```javascript
{
 entities: {
   boards: {
    1 :{
     id: 1,
     title: "Rebuilding Smokey's Joe Coffee Shop",
     ownerId: 21,
     visibility: true
    },
    2 :{
     id: 2,
     title: "3D modeling a person",
     ownerId: 42,
     visibility: false
    },
    3 :{
     id: 1,
     title: "Getting a new job",
     ownerId: 21,
     visibility: false
    }
   },
   lists: {
    1 :{
     id: 1,
     title: "Test List 1",
     boardId: 1,
    },
    2 :{
     id: 2,
     title: "Test List 2",
     boardId: 1,
    },
    3 :{
     id: 3,
     title: "Test List 3",
     boardId: 3,
    }
    4 :{
     id: 4,
     title: "Test List 3",
     boardId: 1,
    }
   },
   cards: {
    1 :{
     id: 1,
     title: "Test Card",
     listId: 1,
    },
    2 :{
     id: 2,
     title: "Test Card 2",
     listId: 1,
    },
    3 :{
     id: 3,
     title: "Test Card 3",
     listId: 2,
    }
    4 :{
     id: 4,
     title: "Test Card 4",
     listId: 2,
    }
   },
   comments: {
    1 :{
     id: 1,
     body: "Testing",
     userId: 21,
     cardId: 3
    },
    2 :{
     id: 2,
     body: "More testing",
     userId: 42,
     cardId: 3
    },
    3 :{
     id: 3,
     body: "More testing needed",
     userId: 42,
     cardId: 2
    },
    4 :{
     id: 4,
     body: "More testing required",
     userId: 21,
     cardId: 1
    }
   },
   labels: {
    1 :{
     id: 1,
     title: "important"
    },
    2 :{
     id: 2,
     title: "to do"
    },
    3 :{
     id: 3,
     title: "backburner"
    }
    4 :{
     id: 4,
     title: ""
    }
   },
   boardMemberships: {
    1 :{
     id: 1,
     boardId: 2,
     userId: 42
    },
    2 :{
     id: 2,
     boardId: 3,
     userId: 21
    },
    3 :{
     id: 3,
     boardId: 1,
     userId: 21
    },
    4 :{
     id: 4,
     boardId: 3,
     userId: 42
    }
   },
   cardLabels: {
    1 :{
     id: 1,
     cardId: 2,
     labelId: 3
    },
    2 :{
     id: 2,
     cardId: 2,
     labelId: 3
    },
    3 :{
     id: 3,
     cardId: 1,
     labelId: 4
    },
    4 :{
     id: 4,
     cardId: 3,
     labelId: 1
    }
   },
   users: {
    21 :{
     id: 21,
     username: "joeswanson"
    },
    42 :{
     id: 42,
     username: "janedoe"
    }
   }
 },
 ui: {
  loading: true/false
 },
 errors: {
  sessionErrors: ["Incorrect username/password", "Password must be 8 characters long", "Username can't be empty", "Username is already taken"],
  boardFormErrors: ["Board title can't be empty"],
  boardAccessErrors: ["You do not have permission to view this board."],
  listFormErrors: ["List title can't be empty"],
  cardFormErrors: ["Card title can't be empty"],
  commentFormErrors: ["Comment title can't be empty"] 
 },
 session: {currentUserId: 42}
}

```