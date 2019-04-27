`users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| first_name      | string    | not null              |
| last_name       | string    | not null              |
| email           | string    | not null, unique      |
| zip_code        | integer   | not null              |
| state           | string    | not null              |
| password_digest | string    | not null              |
| session_token   | string    | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* Details *
Index on [id, session_token]

`sites`
| column name       | data type | details                  |
|-------------------|-----------|--------------------------|
| id                | integer   | not null, primary key    |
| name              | string    | not null                 |
| capacity          | integer   | not null                 |
| rv_allowed        | boolean   | not null, default: false |
| pet_allowed       | boolean   | not null, default: false |
| bike_activity     | boolean   | not null, default: false |
| hike_activity     | boolean   | not null, default: false |
| lat               | float     | not null                 |
| long              | float     | not null                 |
| state             | string    | not null                 |
| profile_photo_url | string    | not null                 |
| created_at        | datetime  | not null                 |
| updated_at        | datetime  | not null                 |

* details *
index on [id, state]

`spots`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| site_id     | integer   | not null, foreign key |
| capacity    | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |column name	data type	details
id	integer	not null, primary key
first_name	string	not null
last_name	string	not null
email_address	string	not null, unique
password_digest	string	not null
session_token	string	not null, unique
timestamps	datetime	not null

* details *
index on [id, site_id]

`bookings`
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | not null, primary key    |
| user_id     | integer   | not null, foreign key    |
| site_id     | integer   | not null, foreign key    |
| spot_id     | integer   | not null, foreign key    |
| start_date  | date      | not null                 |
| end_date    | date      | not null                 |
| reviewed    | boolean   | not null, default: false |
| created_at  | datetime  | not null                 |
| updated_at  | datetime  | not null                 |


* details *
index on [id, user_id, spot_id, site_id]

`reviews`
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | not null, primary key    |
| user_id     | integer   | not null, foreign key    |
| site_id     | integer   | not null, foreign key    |
| spot_id     | integer   | not null, foreign key    |
| stars       | float     | not null, min: 0, max: 5 |
| title       | string    | not null                 |
| body        | text      | not null                 |
| created_at  | datetime  | not null                 |
| updated_at  | datetime  | not null                 |

* details *
index on [id, user_id, spot_id, site_id]


