# Database Schema
## `users`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| username | string | not null, indexed |
| email | string | not null, indexed, unique |
| image_url | string | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | string | not null |
| updated_at | string | not null |
* index on `username, unique: true`
* index on `session_token, unique: true`
* has_many `bills`, `friends`, and `comments`
* has_one `transaction_history`


## `friends`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| friend1_id | integer | not null, indexed, foreign key |
| friend2_id | integer | not null, indexed, foreign key |
| created_at | string | not null |
| updated_at | string | not null |
* index on `friend1_id` and `friend2_id` combo
* belongs_to `users` through `friend1_id` and `friend2_id`


## `bills`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| creator_id | integer | not null, indexed, foreign key |
| description | string | optional: true |
| created_at | string | not null |
| updated_at | string | not null |
* `has_many` `debtors`, `creditors`, and `comments`


## `debtors`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| bill_id | integer | not null, indexed, foreign key |
| debtor_id | integer | not null, indexed, foreign key |
| amount | float | not null |
| created_at | string | not null |
| updated_at | string | not null |
* `belongs_to` `users` through `debtor_id`
* `belongs_to` `bills` through `bill_id`


## `creditors`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| bill_id | integer | not null, indexed, foreign key |
| creditor_id | integer | not null, indexed, foreign key |
| amount | float | not null |
| created_at | string | not null |
| updated_at | string | not null |
* `belongs_to` `users` through `creditor_id`
* `belongs_to` `bills` through `bill_id`


## `comments`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| author_id | integer | not null, indexed, foreign key |
| bill_id | integer | not null, indexed, foreign key |
| body | string | not null |
| created_at | string | not null |
| updated_at | string | not null |
* `belongs_to` `users` through `author_id`
* `belongs_to` `bills` through `bill_id`

