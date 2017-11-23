# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
  
## `artists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `tm_id`              | string    | not null                       |
| `name`               | string    | not null                       |
| `image_url`          | string     | not null                      |
| `tm_url`             | string     | not null                      |
| `upcoming_events`    | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `tm_id` references `Ticketmaster's attraction_id`  
  
## `trackings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `artist_id`       | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `concerts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `artist_id`          | integer   | not null, foreign key          |
| `tm_id`              | string    | not null                       |
| `tm_attraction_id`   | string    | not null                       |
| `name`               | string    | not null                       |
| `tm_url`             | string     | not null                      |
| `date_time`          | string     | not null                      |
| `local_date`         | string     | not null                      |
| `local_time`         | string     | not null                      |
| `timezone`           | string     | not null                      |
| `image_url`          | string     | not null                      |
| `locale`             | string     | not null                      |
| `venue_name`         | string     | not null                      |
| `venue_lat`          | string     | not null                      |
| `venue_long`         | string     | not null                      |
| `venue_address`      | string     | not null                      |
| `price_range`        | string     | not null                      |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `tm_id` references `Ticketmaster's event id`  
+ concert belongs to an artist