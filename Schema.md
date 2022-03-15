## `users`

|Column Name | Data Type | Details|
|---|---|---|
|`id`|integer|not null, primary key|
|`first_name`|string|not null|
|`last_name`|string|not null|
|`email`|string|not null, indexed, unique|
|`session_token`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`created_at`|datetime|not null|
|`updated at`|datetime|not null|
  * a `user` has many `reviews`

## `businesses`

|Column Name | Data Type | Details|
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed|
|`address`|string|not null, unique|
|`city`|string|not null|
|`state`|string|not null|
|`lat`|decimal|not null|
|'lng'|decimal|not null|
|`phone`|string|not null|
|`website`|string| |
|`category`|string|not null|
|`price_range`|string|not null|
|`created_at`|datetime|not null|
|`updated at`|datetime|not null|
  * a `business` has many `reviews`

## `reviews`

|Column Name | Data Type | Details|
|---|---|---|
|`id`|integer|not null, primary key|
|`body`|string|not null|
|`rating`|integer|not null|
|`user_id`|integer|not null, indexed, foreign key|
|`business_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated at`|datetime|not null|
  * a `review` belongs to one `user`
  * a `review` belongs to one `business`