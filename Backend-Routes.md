# **Backend Routes**

## **API Endpoints**

**users**

* GET /api/users/:id - looks up logged in user's dashboard (shows transactions, bills, friends etc.)
* POST /api/users - creates a new user

**friends**

* POST /api/friends/ - adds another user as a friend
     params: { friends: { friend_id: 1 } }
(* DELETE /api/friends/:id - deletes a user as a friend)

**session**

* POST /api/session - log in
* DELETE /api/session - log out


**bills**

* GET /api/bills/:id - looks up a bill and sends back all comments
* POST /api/bills/ - creates a bill
* PATCH /api/bills/:id - edits a bill
* DELETE /api/bills/:id - removes a bill


**transactions**

* POST /api/bills/:id/transactions/ - pays a bill

**comments**

* POST /api/bills/:id/comment/ - posts a comment for a bill
(* DELETE /api/comments/:id - deletes a comment for a bill)