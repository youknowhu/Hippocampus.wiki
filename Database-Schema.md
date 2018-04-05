## `users`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `img_url` | string | not null |
| `password_digest` | string | not null |
| `zip` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `session_token, unique: true`


## `listings`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `host_id`  | integer |  not null, indexed, foreign key |
| `title` | string | not null |
| `body` | textarea | not null |
| `daily_cost` | integer | not null |
| `is_private` | boolean | not null |
| `is_camping` | boolean | not null _(alternative is glamping)_ |
| `allows_pets` | boolean | not null |
| `max_capacity` | integer | not null |
| `check_in_after` | string | not null | 
| `check_out_before` | string | not null | 
| `lat` | float | not null | 
| `lng` | float | not null |
| `icon_url` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on foreign key `host_id`, which  references `users`

## `listing_photos` 
| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `listing_id` | integer | not null, indexed, foreign key  |
| `image_url` | string | not null | 
| `order` | integer | not null _(used to order photos on listing, use order `1` for cover photo)_ |

* index on foreign key `listing_id`, which  references `listings`
* index on [`listing_id`, `photo_order`], unique: true

## `bookings`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `guest_id`  | integer |  not null, indexed, foreign key |
| `listing_id`  | integer |  not null, indexed, foreign key |
| `start_date` | date | not null |
| `end_date` | date | not null |
| `num_guests` | integer | not null  |
| `total_cost` | float | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on foreign key `guest_id`, which  references `users`
* index on foreign key `listing_id`, which  references `listings`

## `reviews`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `user_id`  | integer |  not null, indexed, foreign key |
| `listing_id` | integer | not null, indexed, foreign key |
| `body`  | textarea |  not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on foreign key `user_id`, which  references `users`
* index on foreign key `listing_id`, which  references `listings`


