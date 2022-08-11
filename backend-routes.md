# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user information of the specified user
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - edit information of the specified user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reviews`
+ `GET /api/reviews` - returns all reviews
+ `GET /api/reviews/:id` - returns specific review
+ `POST /api/reviews` - create a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `lists`
+ `GET /api/lists` - returns all lists
+ `GET /api/lists/:id` - returns specific list
+ `POST /api/lists` - create a list
+ `PATCH /api/lists/:id` - edit a list
+ `DELETE /api/lists/:id` - remove a list

### `comments`
+ `POST /api/comments` - create a new comment
+ `PATCH /api/comments/:id` - edit an existing comment
+ `DELETE /api/comments/:id` - delete an existing comment