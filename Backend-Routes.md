# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:userId` - returns the user information for the friends page and for the dashboard, will also return related bills
* `POST /api/users` - signs up a new user

### `session`
* `POST api/session` - log in
* `DELETE api/session` - log out

### `bills`
* `POST api/bills` - make new bill
* `DELETE api/bills/:billId` - delete a bill
* `GET api/bills` - get all bills, relevant to user
* `GET api/bills/:billId` - get a bill, for bill show page, will grab comments
* `PATCH api/bills/:billId` - edit a bill

### `friends`
* `POST api/friends` - make new friend connection
* `DELETE api/friends/:friendId` - delete a friend
* `GET api/friends` - get all friends
* `GET api/friends/:friendId` - redirects to user show page

### `comments`
* `POST api/bills/:billId/comments` - make new comment
* `DELETE api/bills/:billId/comments/:commentId` - delete a comment
* `GET api/bills/:billId/comments` - get all comments, relevant to a bill
* `GET api/bills/:billId/comments/:commentId` - get a comment, for user activity page
* `PATCH api/bills/:billId/comments/:commentId` - edit a comment
