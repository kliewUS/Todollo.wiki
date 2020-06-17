```
{
 entities: {
   boards: {
    1 :{
     id: 1,
     title: "Rebuilding Smokey's Joe Coffee Shop",
     owner_id: 21,
     visibility: true
    },
    2 :{
     id: 2,
     title: "3D modeling a person",
     owner_id: 42,
     visibility: false
    },
    3 :{
     id: 1,
     title: "Getting a new job",
     owner_id: 21,
     visibility: false
    }
   },
   lists: {
    1 :{
     id: 1,
     title: "Test List 1",
     board_id: 1,
    },
    2 :{
     id: 2,
     title: "Test List 2",
     board_id: 1,
    },
    3 :{
     id: 3,
     title: "Test List 3",
     board_id: 3,
    }
    4 :{
     id: 4,
     title: "Test List 3",
     board_id: 1,
    }
   },
   cards: {
    1 :{
     id: 1,
     title: "Test Card",
     list_id: 1,
    },
    2 :{
     id: 2,
     title: "Test Card 2",
     list_id: 1,
    },
    3 :{
     id: 3,
     title: "Test Card 3",
     list_id: 2,
    }
   },
   comments: {
    1 :{
     id: 1,
     body: "Testing",
     user_id: 21,
     card_id: 3
    },
    2 :{
     id: 2,
     body: "More testing",
     user_id: 42,
     card_id: 3
    },
    3 :{
     id: 3,
     body: "More testing needed",
     user_id: 42,
     card_id: 2
    },
    4 :{
     id: 4,
     body: "More testing required",
     user_id: 21,
     card_id: 1
    }
   },
   labels: {
    1 :{
     id: 1,
     title: "important",
     card_id: 1,
    },
    2 :{
     id: 2,
     title: "to do",
     card_id: 1,
    },
    3 :{
     id: 3,
     title: "backburner",
     card_id: 2,
    }
   }
 },
 users: {
  id: 21,
  id: 42
 },
 ui: {
  loading: true/false
 },
 errors: {
  login: ["Incorrect username/password"],
  boardForm: ["Board title can't be empty"],
  boardAccess: ["You don't not have permission to view this board."]
 },
 session: {currentUserId: 42}
}

```