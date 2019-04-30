### `users`

| **column name** | **data type** | **details**                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `first_name`      | string    | not null                       |
| `last_name`       | string    | not null                       |
| `email`           | string    | not null, unique               |
| `zip_code`        | integer   | not null                       |
| `state`           | string    | not null                       |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, unique, indexed      |


### `sites`

| **column name** | **data type** | **details**                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key, indexed |
| `host_id`           | integer   | not null, primary key, indexed |
| `name`              | string    | not null                       |
| `rv_allowed`        | boolean   | not null, default: false       |
| `pet_allowed`       | boolean   | not null, default: false       |
| `bike_activity`     | boolean   | not null, default: false       |
| `hike_activity`     | boolean   | not null, default: false       |
| `latitude`               | float     | not null                       |
| `longitude`              | float     | not null                       |
| `state`             | string    | not null                       |
| `profile_photo_url` | string    | not null                       |

* `host_id` will reference a user which owns the site
* Site will belong_to a User

### `spots`

| **column name** | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key, indexed |
| `site_id`    | integer   | not null, foreign key, indexed |
| `host_id`    | integer   | not null, primary key, indexed |
| `capacity`   | integer   | not null                       |


* `site_id` will reference a site which the spot is from
* spot will belong_to a site
* `host_id` will reference a user which owns the spot


### `bookings`

| **column name** | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key, indexed |
| `user_id`     | integer   | not null, foreign key, indexed |
| `site_id`     | integer   | not null, foreign key, indexed |
| `spot_id`    | integer   | not null, foreign key, indexed |
| `group_size` | integer   | not null |
| `start_date`  | date      | not null                       |
| `end_date`    | date      | not null                       |
| `approved`    | boolean      | not null, default: false                       |
| `reviewed`    | boolean   | not null, default: false       |

* `user_id` will reference the user creating a booking
* `site_id` will reference the site that booking is for
* `spot_id` will reference the spot within a site the booking is for
* booking will belong_to a site
* booking will belong_to a spot
* booking will belong_to a user

### `reviews`

| **column name** | **data type** | **details**                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key, indexed |
| `user_id`     | integer   | not null, foreign key, indexed |
| `site_id`     | integer   | not null, foreign key, indexed |
| `booking_id`     | integer   | not null, foreign key, indexed |
| `stars`       | float     | not null                       |
| `title`       | string    | not null                       |
| `body`        | text      | not null                       |

* `user_id` will reference the user creating a review
* `site_id` will reference the site the review is for
* review will belong_to a user
* review will belong_to a site
* review will belong_to a booking