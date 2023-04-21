# Database Schema

## `users`

| column name      |   data type   |          details          |
|------------------|:-------------:|---------------------------|
| `id`             |  bigint       | not null, primary key     |
| `username`       |  string       | not null, indexed, unique |
| `email`          |  string       | not null, indexed, unique |
| `password_digest`|  string       | not null                  |
| `session_token`  |  string       | not null, unique          |
| `created_at`     |  datetime     | not null                  |
| `updated_at`     | datetime      | not null                  |

+ index on email, unique: true
+ index on session_token, unique: true
+ has_many favorites
+ has_many listings

## `listings`

| column name      |   data type   |             details           |
|------------------|:-------------:|-------------------------------|
| `id`             |  bigint       | not null, primary key         |
| `address`        |  string       | not null, indexed, unique     |
| `street`         |  string       | not null, indexed             |
| `city`           |  string       | not null, indexed             |
| `state`          |  string       | not null, indexed             |
| `ZIP code`       |  string       | not null, indexed, unique     |
| `market_status`  |  boolean      | not null, indexed             |
| `home_value`     |  integer      | not null, indexed             |
| `rent_estimate`  |  string       | not null, indexed             |
| `home_overview`  |  text         | not null                      |
| `author_id`      |  integer      | not null, indexed, foreign key|
| `created_at`     |  datetime     | not null                      |
| `updated_at`     |  datetime     | not null                      |
+ author_id references users


## `favorites`

| column name      |   data type   |              details               |
|------------------|:-------------:|------------------------------------|
| `id`             |  bigint       | not null, primary key              |
| `user_id`        |  bigint       | not null, indexed, foreign key     |
| `listing_id`     |  bigint       | not null, indexed, foreign key     |
| `created_at`     |  datetime     | not null                           |
| `updated_at`     |  datetime     | not null                           |

+ user_id references users
+ listing_id references listings
+ belongs_to user
+ belongs_to listing
