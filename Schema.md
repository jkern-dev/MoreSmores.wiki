`users`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `first_name`      | string    | not null                       |
| `last_name`       | string    | not null                       |
| `email`           | string    | not null, unique               |
| `zip_code`        | integer   | not null                       |
| `state`           | string    | not null                       |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, unique               |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* Users will has_many Booking
* Users will has_many Review
* Users will has_many Site
* Users will has_many Spot

`sites`

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key, indexed |
| `host_id`           | integer   | not null, primary key, indexed |
| `name`              | string    | not null                       |
| `rv_allowed`        | boolean   | not null, default: false       |
| `pet_allowed`       | boolean   | not null, default: false       |
| `bike_activity`     | boolean   | not null, default: false       |
| `hike_activity`     | boolean   | not null, default: false       |
| `lat`               | float     | not null                       |
| `long`              | float     | not null                       |
| `state`             | string    | not null                       |
| `profile_photo_url` | string    | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* Site will belong_to host(User)
* Site will has_many Spot
* Site will has_many Review

`spots`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key, indexed |
| `site_id`    | integer   | not null, foreign key, indexed |
| `host_id`    | integer   | not null, primary key, indexed |
| `capacity`   | integer   | not null                       |
| `created_at` | datetime  | not null                       | 
| `updated_at` | datetime  | not null                       |


* Spot will belong_to Site 
* Spot will belong_to host(User)
* Spot will has_many Booking


`bookings`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key, indexed |
| `user_id`     | integer   | not null, foreign key, indexed |
| `site_id`     | integer   | not null, foreign key, indexed |
| `spot_id`    | integer   | not null, foreign key, indexed |
| `group_size` | integer   | not null, foreign key, indexed |
| `start_date`  | date      | not null                       |
| `end_date`    | date      | not null                       |
| `approved`    | boolean      | not null, default: false                       |
| `reviewed`    | boolean   | not null, default: false       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* Booking will belong_to Site
* Booking will belong_to Spot
* Booking will belong_to User

`reviews`

| column name | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key, indexed |
| `user_id`     | integer   | not null, foreign key, indexed |
| `site_id`     | integer   | not null, foreign key, indexed |
| `stars`       | float     | not null, min: 0, max: 5       |
| `title`       | string    | not null                       |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* Review will belong_to User
* Review will belong to Site