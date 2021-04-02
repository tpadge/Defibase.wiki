# Postgres Database Scema

## `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `buying_power`    | integer       |                           |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `email, unique true`
* index on `session_token`, unique true

## `coins`
| **column name**  | **data type** | **details**               |
|------------------|---------------|---------------------------|
| `id`             | integer       | not null, primary key     |
| `name`           | string        | not null, indexed, unique |
| `symbol`         | string        | not null, indexed, unique |
| `current_price`  | float         |                           |
| `market_cap`     | float         |                           |
| `percent_change` | float         |                           |
| `created_at`     | datetime      | not null                  |
| `updated_at`     | datetime      | not null                  |
* index on `name, unique true`
* index on `symbol, unique true`

## `holdings`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign_key |
| `coin_id`       | integer       | not null, indexed, foreign_key |
| `stack_size`    | float         |                                |
| `value`         | float         |                                |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `user_id` points to `users`
* `coin_id` points to `coins`
* index on `user_id, unique true`
* index on `coin_id, unique true`
* value represents total holdings value

## `watched_coins`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `user_id`       | integer       | not null, indexed, foreign_key |
| `coin_id`       | integer       | not null, indexed, foreign_key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `user_id` points to `users`
* `coin_id` points to `coins`





