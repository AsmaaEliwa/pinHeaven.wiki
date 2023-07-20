# Postgres Database Schema

### ` users `

| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
|`email`            |string     |not null, indexed, unique  | 
| `birth_date `     | date      |not null                   |   

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many pins
* has_many boards
* has_many followers
* has_many followings

### `pins`
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `description` | string    |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `user_id`
* belongs_to user
* optional description

### `boards `
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `description` | data      |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `user_id`
* has_many pins
* belongs_to user

### `follows `
| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `follower_id`  | integer   | not null, indexed, foreign key |
| `following_id` | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `follower_id`
* index on `following_id`
* index on` [:follower_id, :following_id], unique: true`
* belongs_to user

### `likes`
| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `name`         | string    | not null                       |
| `follower_id`  | integer   | not null, indexed, foreign key |
| `following_id` | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `liker_id`
* index on `pin_id`
* index on `[:liker_id, :pin_id], unique: true`
* belongs_to user

### `comments `
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | data      | not null                       |
| `user_id`    | integer   | not null, indexed, foreign key |
| `pin_id`     | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `user_id`
* index on `pin_id`
* belongs_to user

### `board_pins`
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| ` id  `      | integer   | not null, primary key          |  
| `board_id`   | integer   | not null, indexed, foreign key |       
| `pin_id`     | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
*  joins table
* index on `pin_id`
* index on `board_id`
* index on `[:board_id, :pin_id], unique: true`
