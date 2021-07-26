* Here is the information about the API Routes

# Users
* `GET - /api/users/:id` Get a specific user by id
* `PUT - /api/users/:id` Edit profile

# Session
* `POST - /api/session/signup` Sign up
* `POST - /api/session/login` Log in
* `DELETE - /api/session/logout` Log out

# Posts
* `GET - /api/posts` Get all posts
* `POST - /api/posts` Post a post
* `PUT - /api/posts/:id` Edit a post
* `DELETE - /api/posts/id` Delete a post

# Comments
* `GET - /api/comments` Get all comments
* `POST - /api/comments` Post a comment
* `PUT - /api/comments/:id` Edit a comment
* `DELETE - /api/comments/:id` Delete a comment

# Likes
* `GET - /api/likes` Get all likes
* `POST - /api/posts/:id/likes` Post a like on a post
* `POST - /api/comments/:id/likes` Post a like on a comment 
* `DELETE - /api/likes/:id` Delete a like from a comment or post

# Follow
* `GET - /api/followers` Get all followers
* `GET - /api/followers/following` Get all people you are following
* `POST - /api/followers` Follow someone
* `DELETE - /api/followers/:id` Delete following from someone
