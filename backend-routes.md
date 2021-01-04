# Backend Routes

## HTML

-   `GET /` `StaticPagesController#root`

## API Endpoints

## `users`

-   `GET /api/users` - returns the information for all users
-   `POST /api/users` - sign up
-   `PUT /api/users/:id` - update a user's information
-   `DELETE /api/users/:id` - delete a user account

## `posts and post likes`

-   `GET /api/posts` - returns the information for all posts
-   `GET /api/posts1` - returns the information for a specific post
-   `POST /api/posts` - create a post
-   `PUT /api/posts/:id` - update a post
-   `DELETE /api/posts/:id` - delete a post
-   `POST /api/posts/:post_id/likes` - like a post
-   `DELETE /api/posts/:post_id/likes/:id` - unlike a post

## `follows`

-   `POST /api/users/:user_id/follows` - follow a user
-   `DELETE /api/users/:user_id/follows/:id` - unfollow a user

## `saves`

-   `POST /api/posts/:post_id/saves` - save a post
-   `DELETE /api/posts/:post_id/saves/:id` - unsave a post

## `comments and comment likes`

-   `POST /api/posts/:postId/comments` - comment on a post
-   `DELETE /api/posts/:postId/comments/:id` - delete a comment
-   `POST /api/posts/:postId/comments/:comment_id/likes` - like a comment
-   `DELETE /api/posts/:postId/comments/:comment_id/likes/:id` - unlike a comment

## `notifications`

-   `GET /api/notifications` - get all notifications
-   `POST /api/notifications` - create new notification

## `session`

-   `POST /api/session` - log in
-   `DELETE /api/session` - log out
