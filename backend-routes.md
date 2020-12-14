# Backend Routes

## HTML

-   `GET /` `StaticPagesController#root`

## API Endpoints

## `users`

-   `GET /api/users` - returns the information for all users
-   `POST /api/users` - sign up
-   `GET /api/users/:id` - view specific user information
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

-   `GET /api/comments` - view all comments
-   `DELETE /api/comments/:id` - delete a comment

-   `POST /api/comments/:comment_id/likes` - like a comment
-   `DELETE /api/comments/:comment_id/likes/:id` - unlike a comment

## `notifications`

-   `GET /api/notifications` - view all notifications
-   `POST /api/notifications` - create new notification

-   `POST /api/hashtags` - create new hashtag

-   `POST /api/taggings` - tag a user/hashtag
-   `DELETE /api/taggings/:id` - untag a user/hashtag

## `session`

-   `POST /api/session` - log in
-   `DELETE /api/session` - log out
