 ```javascript
entities: {
    users: {
      1: {
        id: 1,
        username: "homersimpson",
        email: "homer@simpsons.com",
        img_url: "https://cdn.pixabay.com/photo/2013/07/13/01/10/homer-simpsons-155238_960_720.png",
        balance: -100.00
      },
      2: {
        id: 2,
        username: "margesimpson",
        email: marge@simpsons.com,
        img_url: "https://cdn.pixabay.com/photo/2016/01/14/20/27/fan-art-1140718_960_720.png" ,
        balance: 50.00
      },
      3: {
        id: 3,
        username: "bartsimpson",
        email: bart@simpsons.com,
        img_url: "https://cdn.pixabay.com/photo/2015/03/01/21/44/bart-655318_960_720.png",
        balance: 50.00
      }
    }
    friends: {
      1: {
        id: 1,
        user_id: 2
      },
      2: {
        id: 2,
        user_id: 2
      }
    },
    bills: {
      5: {
        id: 5,
        user_id: 1,
        description: "dinner",
        transaction_id: 9,
        friend_id: 2,
        bill_balance: -$50.00
      },
      10: {
        id: 10,
        user_id: 1,
        description: "August allowance",
        transaction_id: 4,
        friend_id: 3,
        bill_balance: -50.00
      }
    }
    transactions: {
      9: {
        id: 9,
        user_id: 1,
        bill_id: 5,
        friend_id: 2,
        description: "dinner",
        date: 07/31/18
      },
      15: {
        id: 15,
        user_id: 1,
        bill_id: 10,
        friend_id: 3,
        description: "August allowance",
        date: 08/01/18
      }
    }
    comments: {
      11: {
        id: 11,
        body: "Thanks for dinner!" ,
        user_id: "2",
        friend_id: 1,
        bill_id: "5"
      },
      30: {
        id: 30,
        body: "Time to pay up!" ,
        user_id: "3",
        friend_id: 1,
        bill_id: "10"
      }
    }
  },
  errors: {
    login: ["Invalid username/password"],
    bills: ["Balance cannot be $0.00"]
    comments: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 1 }
}```