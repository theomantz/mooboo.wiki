# Postgres Database Schema

## **`users`**

| Column Name       | Data Type | Details                   |
|-------------------|:---------:|---------------------------|
| `id`              |  integer  | not null, primary key     |
| `email`           |   string  | not null, indexed, unique |
| `password_digest` |   string  | not null                  |
| `username`        | string    | not null, indexed, unique |
| `session_token`   |   string  | not null, indexed, unique |
| `about`           | text      |                           |
| `website URL`     | string    |                           |
| `location`        | string    |                           |
| `created_at`      |  datetime | not null                  |
| `updated_at`      |  datetime | not null                  |

* Index on `email, unique: true`
* Index on `username, unique: true`
* Index on `session_token, unique: true`


## **`boards`**

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `user_id`    | integer   | not null, indexed, foreign key |
| `title`      | string    | not null, indexed              |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* Index on `user_id` 
* `user_id` references `users`
* Index on `title`
* `has_many` association `pin-board`
* `has_many through pin-board` assocation `pins`

## **`pins`**

| Column Name                  | Data Type | Details                        |
|------------------------------|-----------|--------------------------------|
| `id`                         | integer   | not null, indexed, primary key |
| `uploader_id`                | integer   | not null, indexed, foreign key |
| `title`                      | integer   | not null, indexed              |
| `image_url/image_file_url`   | string   | not null                       |
| `created_at`                 | datetime  | not null                       |
| `updated_at`                 | datetime  | not null                       |

* Index on `uploader_id`
* `uploader_id` references `users`
* Index on `title`
* `has_many` association `pin-board`
* `has_many through pin-board` association `board`


## **`pin-board`**

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `pin_id`     | integer   | not null, indexed, foreign key |
| `board_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* Index on `pin_id, unique: true`
* `pin_id` references `pins`
* Index on `board_id, unique: true`
* `board_id` references `board`
* `belongs_to` association `board`
* `belongs_to` association `pin`