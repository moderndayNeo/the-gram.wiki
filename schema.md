# Postgres Database Schema

## `users`

| column name       | data type | details                                 |
| ----------------- | --------- | --------------------------------------- |
| `id`              | integer   | not null, primary key                   |
| `username`        | string    | not null, indexed, unique, length (30)  |
| `name`            | string    | not null, length (30)                   |
| `email`           | string    | not null, indexed, unique, length (254) |
| `bio`             | string    | null, length (150)                      |
| `password_digest` | string    | not null                                |
| `session_token`   | string    | not null, indexed, unique               |
| `created_at`      | datetime  | not null                                |
| `updated_at`      | datetime  | not null                                |

### Index

```rb
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
```

### Associations

```rb
has_many :posts,
   class_name: :Post,
   foreign_key: :author_id,
   dependent: :destroy

has_many :comments,
   class_name: :Comment,
   foreign_key: :author_id,
   dependent: :destroy

has_many :post_likes, -> { where likeable_type: "Post" },
   class_name: :Like,
   foreign_key: :liker_id

has_many :liked_posts,
         through: :post_likes,
         source: :liker

has_many :follows, -> { where followee_type: "User" },
    class_name: :Follow,
    foreign_key: :followee_id

has_many :followers, through: :follows, source: :follower

has_many :outgoing_follows,
    class_name: :Follow,
    foreign_key: :follower_id

has_many :followed_users,
    through: :outgoing_follows,
    source_type: :User,
    source: :followee

has_many :followed_hashtags,
    through: :outgoing_follows,
    source_type: :Hashtag,
    source: :followee

has_many :saves,
   class_name: :Save,
   foreign_key: :user_id

has_many :saved_posts, through: :saves, source: :post

has_many :notifications,
    class_name: :Notification,
    foreign_key: :notified_user_id

has_one_attached :photo
```

## `posts`

| column name  | data type | details                               |
| ------------ | --------- | ------------------------------------- |
| `id`         | integer   | not null, primary key                 |
| `author_id`  | integer   | not null, foreign key (User), indexed |
| `caption`    | string    | null, length (2200)                   |
| `location`   | string    | null                                  |
| `created_at` | datetime  | not null                              |
| `updated_at` | datetime  | not null                              |

### Index

```rb
* index on `author_id`
* index on `created_at`
```

### Associations

```rb
belongs_to :author,
   class_name: :User,
   foreign_key: :author_id

has_many :likes, as: :likeable

has_many :comments,
   class_name: :Comment,
   foreign_key: :post_id,
   dependent: :destroy

has_many :taggings,
   class_name: :Tagging,
   foreign_key: :post_id,
   dependent: :destroy

has_many :hashtags, through: :taggings, source: :hashtag

has_one_attached :photo
```

## `comments`

| column name         | data type | details                               |
| ------------------- | --------- | ------------------------------------- |
| `id`                | integer   | not null, primary key                 |
| `author_id`         | integer   | not null, indexed, foreign key (User) |
| `post_id`           | integer   | not null, indexed, foreign key (Post) |
| `parent_comment_id` | integer   | null, indexed, foreign key (Comment)  |
| `content`           | string    | not null, length (300)                |
| `created_at`        | datetime  | not null                              |
| `updated_at`        | datetime  | not null                              |

### Index

```rb
* index on `post_id`
* index on `author_id`
* index on `parent_comment_id`
```

### Associations

```rb
has_many :likes, as: :likeable

has_many :replies,
   class_name: :Comment,
   foreign_key: :parent_comment_id,
   dependent: :destroy

belongs_to :author,
   class_name: :User,
   foreign_key: :author_id

belongs_to :parent_comment,
   class_name: :Comment,
   foreign_key: :parent_comment_id,
   optional: :true

belongs_to :post,
   class_name: :Post,
   foreign_key: :post_id
```

## `likes`

| column name     | data type | details                               |
| --------------- | --------- | ------------------------------------- |
| `id`            | integer   | not null, primary key                 |
| `liker_id`      | integer   | not null, foreign key (User)          |
| `likeable_id`   | integer   | not null, polymorphic (Post, Comment) |
| `likeable_type` | string    | not null                              |
| `created_at`    | datetime  | not null                              |
| `updated_at`    | datetime  | not null                              |

### Index

```rb
* index on `[:liker_id, :likeable_type, :likeable_id], unique: true`
* index on `[:likeable_type, :likeable_id]`
```

### Associations

```rb
belongs_to :likeable, polymorphic: true

belongs_to :liker,
   class_name: :User,
   foreign_key: :liker_id
```

## `follows`

| column name     | data type | details                               |
| --------------- | --------- | ------------------------------------- |
| `id`            | integer   | not null, primary key                 |
| `follower_id`   | integer   | not null, foreign_key (User)          |
| `followee_id`   | integer   | not null, polymorphic (User, Hashtag) |
| `followee_type` | string    | not null                              |
| `created_at`    | datetime  | not null                              |
| `updated_at`    | datetime  | not null                              |

### Associations

```rb
belongs_to :followee, polymorphic: true

belongs_to :follower,
class_name: :User,
foreign_key: :follower_id
```

## `saves`

| column name  | data type | details                               |
| ------------ | --------- | ------------------------------------- |
| `id`         | integer   | not null, primary key                 |
| `user_id`    | integer   | not null, indexed, foreign key (User) |
| `post_id`    | integer   | not null, indexed, foreign key (Post) |
| `created_at` | datetime  | not null                              |
| `updated_at` | datetime  | not null                              |

### Index

```rb
* index on `user_id`
* index on `post_id`
```

### Associations

```rb

belongs_to :user,
   class_name: :User,
   foreign_key: :user_id

belongs_to :post,
   class_name: :Post,
   foreign_key: :post_id
```

## `notifications`

| column name         | data type | details                                       |
| ------------------- | --------- | --------------------------------------------- |
| `id`                | integer   | not null, primary key                         |
| `notified_user_id`  | integer   | not null, indexed, foreign key (User)         |
| `notifiable_id`     | integer   | not null, polymorphic (Like, Comment, Follow) |
| `notifiable_type`   | string    | not null                                      |
| `message`           | string    | not null                                      |
| `read`              | boolean   | not null, default: false                      |
| `source_user_id`    | integer   | not null, foreign_key (User)                  |
| `source_post_id`    | integer   | null, foreign_key (Post)                      |
| `source_comment_id` | integer   | null, foreign_key (Comment)                   |
| `created_at`        | datetime  | not null                                      |
| `updated_at`        | datetime  | not null                                      |

### Index

```rb
* index on `notified_user_id`
* index on `[:notified_user_id, :activity_type, :activity_id], unique: true`
```

### Associations

```rb
belongs_to :notifiable, polymorphic: true

belongs_to :notified_user,
    class_name: :User,
    foreign_key: :notified_user_id

belongs_to :source_user,
      class_name: :User,
      foreign_key: :source_user_id

belongs_to :source_post,
      class_name: :Post,
      foreign_key: :source_post_id,
      optional: true

belongs_to :source_comment,
      class_name: :Comment,
      foreign_key: :source_comment_id,
      optional: true
```

## `hashtags`

| column name  | data type | details               |
| ------------ | --------- | --------------------- |
| `id`         | integer   | not null, primary key |
| `tag_name`   | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

### Index

```rb
* index on `tag_name, unique: true`
```

### Associations

```rb
has_many :taggings,
   class_name: :Tagging,
   foreign_key: :hashtag_id

has_many :posts, through: :taggings, source: :post

has_many :follows, -> { where followee_type: 'Hashtag' },
    class_name: :Follow,
    foreign_key: :followee_id

has_many :followers, through: :follows, source: :follower
```

## `taggings`

| column name  | data type | details                         |
| ------------ | --------- | ------------------------------- |
| `id`         | integer   | not null, primary key           |
| `post_id`    | integer   | not null, foreign key (Post)    |
| `hashtag_id` | integer   | not null, foreign key (Hashtag) |
| `created_at` | datetime  | not null                        |
| `updated_at` | datetime  | not null                        |

### Index

```rb
* index on `[hashtag_id, post_id] unique: true`
* index on `post_id`
```

### Associations

```rb
belongs_to :post,
   class_name: :Post,
   foreign_key: :post_id

belongs_to :hashtag,
   class_name: :Hashtag,
   foreign_key: :hashtag_id
```