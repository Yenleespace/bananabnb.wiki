## `users`

|Column name|Data Type|Details|
|---|---|---|
|`id`|integer|not null, primary key|
|`first_name`|string|not null|
|`last_name`|string|not null| 
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `username, unique: true`
* index on `session_token, unique: true`
* `has_many reservations`
* `has_many listings`
* `has_many reviews`

## `listings`

|Column name|Data Type|Details|
|---|---|---|
|`id`|integer|not null, primary key|
|`host_id`|integer|not null, indexed, foreign key| 
|`title`|string|not null|
|`description`|text|not null|
|`address`|string|not null|
|`state`|string|not null|
|`city`|string|not null|
|`zip_code`|integer|not null|
|`price`|float|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `host_id` references `users`
* `index on host_id`

## `reservations`
|Column name|Data Type|Details|
|---|---|---|
|`id`|integer|not null, primary key|  
|`user_id`|integer|not null, indexed, foreign key| 
|`check_in_date`|datetime|not null|
|`check_out_date`|datetime|not null|
|`num_guests`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
|`listing_id`|integer|not null|

* index on `user_id`
* index on `listing_id`
* `belongs_to user`
* `belongs_to listing`

## `reviews`

|Column name|Data Type|Details|
|---|---|---|
|`id`|integer|not null, primary key| 
|`user_id`|integer|not null, indexed, foreign key|  
|`listing_id`|integer|not null, index, foreign key|
|`review`|text|not null|
|`rating`|float|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `users`
* index on `listing_id`
* `belongs_to user`
* `belongs_to listing`