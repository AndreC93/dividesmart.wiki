```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'hunter2',
        image_url: 'https://i2.wp.com/maximizebusinessmarketing.com/wp-content/uploads/2013/11/hunter.jpg',
        friendsIds: [2],
        billsToPayBackIds: [1],
        billsToCollectIds: [2],
        friendsIds: [2]
      }
      2: {
        id: 2,
        username: 'dragon',
        image_url: 'https://vignette.wikia.nocookie.net/emporea/images/d/d9/Black_dragon_preloader.jpg/revision/latest?cb=20160216171424',
        friendsIds: [1],
        billsToPayBackIds: [2],
        billsToCollectIds: [1],
        friendsIds: [1]
      }
    },
    transactions: {
      bills: {
        1: {
          id: 1,
          creator_id: 1,
          category: 'General'
          amount: 3.50
          description: 'Tacos'
        },
        2: {
          id: 2, 
          creator_id: 2,
          category: 'General'
          amount: 8.65
          description: 'Burgers'
        }
      },
      payments: {
        1: {
          id: 1,
          bill_id: 1,
          user_id: 1,
          amount: -3.50
        },
        2: {
          id: 2,
          bill_id: 2,
          user_id: 2,
          amount: -8.65
        },
        3: {
          id: 3,
          bill_id: 1,
          user_id: 2,
          amount: 3.50
        },
        4: {
          id: 4,
          bill_id: 2,
          user_id: 1,
          amount: 8.65
        }
      }
    },
    social: {
      friends: {
        1: {
          id: 1,
          friend1_id: 1,
          friend2_id: 2
        }
      },
      comments: {
        1: {
          id: 1,
          author_id: 1,
          bill_id: 1,
          body: 'Thanks for the tacos, dragon!'
        },
        2: {
          id: 2,
          author_id: 2,
          bill_id: 1,
          body: 'No problem, hunter2!'
        }
      }
    }
  },
  
  ui: {
    loading: true/false
  },
  
  errors: {
    login: ['Invalid Username/Password!'],
    commentFrom: ["Comment can't be blank!"],
    billForm: ["Amount can't be Zero!"]
  },
  
  session: {
    currentUserId: 1
  }
  
}
```