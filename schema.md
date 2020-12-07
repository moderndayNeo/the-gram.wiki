# Postgres Database Schema

## `users`

| column name  | data type | details |
| ------------- | ------------- | --------|
| `id`  | integer  | not null, primary key |
| `username`  | string  | not null, indexed, unique |
| `name`  | string  | not null, indexed |
| `email`  | string  | not null, indexed, unique |
| `bio`  | string  | null |
| `password_digest`  | string  | not null |
| `session_token`  | string  | not null, indexed, unique |
| `created_at`  | datetime  | not null |
| `updated_at`  | datetime  | not null |

### Index

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### Associations

```rb
has_many :posts
class_name: :Post
foreign_key: :author_id
```
```rb
has_many :comments
class_name: :Comment
foreign_key: :author_id
```

```rb
has_many :likes, through: :comments, source: :likes
```

```rb
has_many :followed_users
class_name: :Follow
foreign_key: :follower_id
```
```rb
has_many :followees, through: :followed_users, source: :followee
```
```rb
has_many :following_users
class_name: :Follow
foreign_key: :followee_id, 
```
```rb
has_many :followers, through: :following_users, source: :follower
```


### `posts`

| column name  | data type | details |
| ------------- | ------------- | --------|
| `id`  | integer  | not null, primary key |
| `author_id`  | string  | not null, indexed, unique |
| `caption`  | string  | not null |
| `location`  | string  | null |
| `created_at`  | datetime  | not null |
| `updated_at`  | datetime  | not null |

### Index

* index on `author_id`

### Associations

```rb
belongs_to :author
class_name: :User
foreign_key: :author_id
```
```rb
has_many :likes, as: :likeable
```

### `comments`

| column name  | data type | details |
| ------------- | ------------- | --------|
| `id`  | integer  | not null, primary key |
| `author_id`  | integer  | not null |
| `parent_id`  | integer  | null |
| `content`  | string  | not null |
| `created_at`  | datetime  | not null |
| `updated_at`  | datetime  | not null |

### Associations
```rb
has_many :likes, as: :likeable
```
```rb
belongs_to :author
class_name: :User,
foreign_key: :author_id
```



### `likes`

| column name  | data type | details |
| ------------- | ------------- | --------|
| `id`  | integer  | not null, primary key |
| `likeable_id`  | integer  | not null |
| `likeable_type`  | integer  | not null |
| `created_at`  | datetime  | not null |
| `updated_at`  | datetime  | not null |

### Associations

```rb
belongs_to :likeable, polymorphic: true
```




### `follows`

| column name  | data type | details |
| ------------- | ------------- | --------|
| `id`  | integer  | not null, primary key |
| `follower_id`  | integer  | not null |
| `followee_id`  | integer  | not null |
| `created_at`  | datetime  | not null |
| `updated_at`  | datetime  | not null |

## Associations

```rb
belongs_to :follower, class_name: :User
```
```rb
    belongs_to :followee, class_name: :User
```