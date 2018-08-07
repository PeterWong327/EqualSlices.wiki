## `users`

column name|data type|details
---|---|---
`id`| integer| not null, primary key
`email` |string| not null, indexed, unique
`username` |string| not null, indexed
`img_url` | string | not null
`password_digest`| string| not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `username`

## `friends`

column name | data type | details
---|---|---
`id` | integer | not null, primary key
`friendee_id` | integer  | not null, indexed, unique, foreign key
`friender_id` | integer  | not null, indexed, unique, foreign key

* `friendee_id` references `users`
* `friender_id` references `users`
* index on `friendee_id`
* index on `friender_id`

## `bills`

column name| data type |details
---|---|---
`id` |integer | not null, primary key
`biller_id` |integer|  not null, indexed, foreign_key
`description` | text | not null
`balance` | float | not null

* `biller_id` references `users`
* index on `biller_id`


## `transactions`

column name | data type | details
---|---|---
`id` |integer | not null, primary key
`bill_id` | integer | not null, indexed, foreign_key
`payee_id` | integer | not null, indexed, foreign_key
`date` | date| not null

* `bill_id` references `bills`
* `payee_id` references `friends`
* index on `bill_id`
* index on `payee_id`

## `comments`

column name| data type |details
---|---|---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign_key
`bill_id` | integer | not null, indexed, foreign_key
`body` | text | not null

* `user_id` references `users`
* `bill_id` references `bills`
* index on `user_id`
* index on `bill_id`