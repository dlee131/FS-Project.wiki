# Postgres Database Schema
`users`
---
| column Name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | bigint   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many reservations`
- `has_many listings`

`listings`
---
| column Name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | bigint   | not null, primary key          |
| `host_id`       | bigint   | not null, indexed, foreign key |
| `title`         | string    | not null                       |
| `description`   | text      | not null                       |
| `city`          | string    | not null, indexed              |
| `state`         | string    | not nul, indexed               |
| `country`       | string    | not null, indexed              |
| `zip_code`      | integer   | not null, indexed              |
| `nightly_price` | integer   | not null                       |
| `num_beds`      | integer   | not null                       |
| `num_bedrooms`  | integer   | not null                       |
| `num_bathrooms` | integer   | not null                       |
| `pets_allowed`          | boolean   | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

- index on `host_id`
- index on `city`
- index on `state`
- index on `country`
- index on `zip_code`
- `has_many reviews`
- `has_many reservations`
- `belongs_to host`

`reservations`
---
| column Name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `listing_id`  | integer   | not null, indexed, foreign key |
| `num_guests`  | integer   | not null                       |
| `start_date`  | datetime  | not null                       |
| `end_date`    | datetime  | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- index on `user_id`
- index on `listing_id`
- `belongs_to user`
- `belongs_ to listing`
 
`reviews`
---
| column Name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint   | not null, primary key          |
| `user_id`     | bigint   | not null, indexed, foreign key |
| `listing_id`  | integer   | not null, indexed, foreign key |
| `rating`      | integer   | not null                       |
| `review`      | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- index on `user_id`
- index on `listing_id`
- `belongs_to user`
- `belongs_to listing`
