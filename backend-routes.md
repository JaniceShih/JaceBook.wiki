# HTML
* GET / StaticPagesController#root

# API Endpoints
## Users
* POST /api/users - sign up, create a user
* GET /api/users/:id - returns a user profile
* PATCH /api/users/:id - edit user profile
* DELETE /api/users/:id - delete a user

## Session
* POST /api/session - log in
* DELETE /api/session - log out

## Posts
* GET /api/posts - all posts
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edits a post
* DELETE /api/posts/:id - deletes a post

## Comments
* POST /api/posts/:post_id/comments - creates a comment on a post
* PATCH /api/comments/:id - edits a comment
* DELETE /api/comments/:id - deletes a comment

## Likes
* POST /api/posts/:postId/like - likes a post
* POST /api/comments/:commentId/like - likes a comment
* DELETE /api/likes/:id - deletes a like from a post or comment

## Friends
* POST /api/friend - add the user to friends list
* DELETE /api/friend/:id - deletes a friend from a user's friends list

## friend_requests
* GET /api/friend_requests - return all friend requests
* POST /api/friend_requests - send a friend request
* PATCH /api/friend_requests/:id  - accept a friend request ?? (after accept a friend request to add friends list)
* DELETE /api/friend_requests/:id - delete a friend request
