## `movies`
```
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null, indexed         |
| `genre`           | string    | not null, indexed         |         
| `release_date`    | datetime  | not null                  |
| `description`     | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `title`
+ index on `genre`
+ `has_many reviews`
+ `has_many ratings`

## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `rating`             | integer   | not null, indexed              |
| `body`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ index on `rating`
+ `belongs_to movie`

## `ratings`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `rating`          | integer   | not null                       |
| `movie_id`        | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key |
| `review_id`       | integer   | foreign key                    |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `review_id` references `reviews`
+ index on `user_id`
+ `belongs_to review`
+ `belongs_to user`
+ `belongs_to movie`

## users

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `has_many reviews`
+ `has_many ratings`