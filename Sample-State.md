```javascript
{
   entities: {
     places: {
       1: {
        id: 1,
        title: "Fergalicious Treehouse",
        body: "Most fergalicious treehouse west of Burbank",
      },
      2: {
        id: 2,
        title: "Mi di Ocré",
        body: "Mediocre space for a mediocre price",
      },
      3: {
        id: 3,
        title: "Buckingham Palace",
        body: "Only humans allowed. Please don't reserve if not human, I don't need a repeat of what happened 
        last time.",
      }
    },
    likes: {
      1: {
        id: 1,
        placeId: "Best treehouse west of Burbank",
        userId: 4

      },
      2: {
        id: 2,
        body: "Mediocre space for a mediocre price",
        userId: 4
      },
    },
    reservations: {
      1: {
        id: 1,
        placeId: "Best treehouse west of Burbank",
        userId: 4

      },
    },
    users: {
      4: {
        id: 4,
        username: "chicken_foot",       
      },
      17: {
        id: 17,
        username: "bear_grills",
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 4 }
}
```
***
