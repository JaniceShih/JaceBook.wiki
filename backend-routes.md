# HTML
* `GET /` - StaticPagesController#root

# API Endpoints
### `users`
* `POST /api/users` - sign up, create a user
* `GET /api/users/:id` - returns a user profile
* `PATCH /api/users/:id` - edit user profile
* `DELETE /api/users/:id` - delete a user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - all posts
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edits a post
* `DELETE /api/posts/:id` - deletes a post

### `comments`
* `POST /api/posts/:post_id/comments` - creates a comment on a post
* `PATCH /api/comments/:id` - edits a comment
* `DELETE /api/comments/:id` - deletes a comment

### `likes`
* `POST /api/posts/:postId/like` - likes a post
=> `POST /api/like/:postId` - likes a post
* `POST /api/comments/:commentId/like` - likes a comment
=> `POST /api/like/:commentId` - likes a comment
* `DELETE /api/likes/:id` - deletes a like from a post or comment

### `friends`
* `GET /api/friends` - return all friend list
* `POST /api/friends` - add the user to friends list
* `DELETE /api/friends/:id` - deletes a friend from a user's friends list

### `friend_requests`
* `GET /api/friend_requests` - return all friend requests
* `POST /api/friend_requests` - send a friend request
* `PATCH /api/friend_requests/:id`  - accept a friend request 
* `DELETE /api/friend_requests/:id` - delete a friend request
