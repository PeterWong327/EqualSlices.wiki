# **Backend Routes**

## **API Endpoints**

**users**

* GET /api/users/:id - looks up another user
* POST /api/users - creates a new user

**friends**

* GET /api/users/friends - returns a list of friends
* POST /api/users/:id/:friend_id - adds another user as a friend
* DELETE /api/users/:id/:friend_id - deletes a user as a friend

**session**

* POST /api/session - log in
* DELETE /api/session - log out


**bills**

* GET /api/bills - returns a list of all bills for logged in user
* GET /api/bills/:id - looks up a bill
* POST /api/bills/:id - creates a bill
* PATCH /api/bills/:id - edits a bill
* DELETE /api/bills/:id - removes a bill


**transactions**

* GET /api/user/:id/transactions - looks up a list of transactions completed
* GET /api/user/:id/transactions/:id - looks up a specific transaction
* POST /api/bills/:id/transactions/:id - pays a bill

**comments**

* POST /api/bills/:id/comment/:id - posts a comment for a bill
* DELETE /api/bills/:id/comment/:id - deletes a comment for a bill