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
has_many :followers
class_name: :User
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

### Associations
```rb
has_many :likes, as: :likeable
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