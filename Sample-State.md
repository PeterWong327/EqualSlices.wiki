 ```javascript
entities: {
    users: {
      1: {
        id: 1,
        username: "homersimpson",
        email: "homer@simpsons.com",
        imgUrl: "https://cdn.pixabay.com/photo/2013/07/13/01/10/homer-simpsons-155238_960_720.png",
        balance: -100.00
      },
      2: {
        id: 2,
        username: "margesimpson",
        email: marge@simpsons.com,
        imgUrl: "https://cdn.pixabay.com/photo/2016/01/14/20/27/fan-art-1140718_960_720.png" ,
        balance: 50.00
      },
      3: {
        id: 3,
        username: "bartsimpson",
        email: bart@simpsons.com,
        imgUrl: "https://cdn.pixabay.com/photo/2015/03/01/21/44/bart-655318_960_720.png",
        balance: 50.00
      }
    }
    friends: {
      1: {
        id: 1,
        userId: 2
      },
      2: {
        id: 2,
        userId: 2
      }
    },
    bills: {
      5: {
        id: 5,
        userId: 1,
        description: "dinner",
        transactionId: 9,
        friendId: 2,
        billBalance: -50.00
      },
      10: {
        id: 10,
        userId: 1,
        description: "August allowance",
        transactionId: 4,
        friendId: 3,
        billBalance: -50.00
      }
    }
    transactions: {
      9: {
        id: 9,
        userId: 1,
        billId: 5,
        friendId: 2,
        description: "dinner",
        date: 07/31/18
      },
      15: {
        id: 15,
        userId: 1,
        billId: 10,
        friendId: 3,
        description: "August allowance",
        date: 08/01/18
      }
    }
    comments: {
      11: {
        id: 11,
        body: "Thanks for dinner!" ,
        userId: "2",
        friendId: 1,
        billId: "5"
      },
      30: {
        id: 30,
        body: "Time to pay up!" ,
        userId: "3",
        friendId: 1,
        billId: "10"
      }
    }
  },
  errors: {
    login: ["Invalid username/password"],
    bills: ["Balance cannot be 0.00"]
    comments: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 1 }
}```