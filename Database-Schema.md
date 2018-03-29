## `users`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `email`  | string |  not null, indexed, unique |
| `img_url` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` |datetime | not null

* index on `email, unique: true`
* index on `session_token, unique: true`


## `listings`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `host_id`  | integer |  not null, indexed, foreign key |
| `title` | string | not null |
| `daily_cost` | float | not null |
| `is_private` | boolean | not null |
| `is_camping` | boolean | not null _(alternative is glamping)_ |
| `allows_pets` | boolean | not null |
| `max_capacity` | integer | not null |
| `check_in_after` | datetime | not null | 
| `check_out_before` | datetime | not null | 
| `location_longitude` | float | not null | 
| `location_latitude` | float | not null |
| `created_at` | datetime | not null |
| `updated_at` |datetime | not null 

* index on foreign key `host_id`, which  references `users`

## `bookings`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `guest_id`  | integer |  not null, indexed, foreign key |
| `listing_id`  | integer |  not null, indexed, foreign key |
| `start_date` | datetime | not null |
| `end_date` | datetime | not null |
| `num_guests` | integer | not null  |
| `total_cost` | float | not null |

* index on foreign key `guest_id`, which  references `users`
* index on foreign key `listing_id`, which  references `listings`