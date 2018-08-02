Users:

column name|data type|details
---|---|---
id| integer| not null, primary key
username| string| not null, indexed
email |string| not null, indexed, unique
img_url | string | not null
password_digest| string| not null
session_token | string | not null, indexed, unique
balance | integer | not null
created_at | datetime | not null
updated_at | datetime | not null

Friends:

column name | data type | details
---|---|---
id | integer | not null, primary key
user_id | integer  | not null

Bills:

column name| data type |details
---|---|---
id |integer | not null, primary key
user_id |integer|  not null
description | text | not null
transaction_id | integer | not null
friend_id | integer |not null
balance | integer | not null

Transactions:

column name | data type | details
---|---|---
id |integer | not null, primary key
user_id | integer | not null
bill_id | integer | not null
friend_id | integer | not null
description | text | not null
date | date| not null

Comments:

column name| data type |details
---|---|---
id | integer | not null, primary key
user_id | integer | not null
bill_id | integer | not null
friend_id | integer | not null
bill_id | integer | not null
body | text | not null