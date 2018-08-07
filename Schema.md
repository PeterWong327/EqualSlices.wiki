## `users`

column name|data type|details
---|---|---
`id`| integer| not null, primary key
`email` |string| not null, indexed, unique
`img_url` | string | not null
`password_digest`| string| not null
`session_token` | string | not null, indexed, unique
`balance` | float | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `email, unique:true`
* index on `session_token, unique: true`

## `friends`

column name | data type | details
---|---|---
`id` | integer | not null, primary key
`user_id` | integer  | not null, indexed, foreign key

* `user_id` references `users`
* index on `user_id`

## `bills`

column name| data type |details
---|---|---
`id` |integer | not null, primary key
`user_id` |integer|  not null
`description` | text | not null
`transaction_id` | integer | not null, foreign_key
`friend_id` | integer |not null, foreign_key
`balance` | float | not null

* `user_id` references `users`
* `transaction_id` references `transactions`
* `friend_id` references `friends`
* index on `user_id`
* index on `transaction_id`
* index on `friend_id`

## `transactions`

column name | data type | details
---|---|---
`id` |integer | not null, primary key
`user_id` | integer | not null, indexed, foreign_key
`bill_id` | integer | not null, indexed, foreign_key
`friend_id` | integer | not null, indexed, foreign_key
`description` | text | not null
`date` | date| not null

* `user_id` references `users`
* `bill_id` references `bills`
* `friend_id` references `friends`
* index on `user_id`
* index on `bill_id`
* index on `friend_id`

## `comments`

column name| data type |details
---|---|---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign_key
`bill_id` | integer | not null, indexed, foreign_key
`friend_id` | integer | not null, indexed, foreign_key
`bill_id` | integer | not null, indexed, foreign_key
`body` | text | not null

* `user_id` references `users`
* `bill_id` references `bills`
* `friend_id` references `friends`
* `transaction_id` references `transactions`
* index on `user_id`
* index on `bill_id`
* index on `friend_id`
* index on `transaction_id`