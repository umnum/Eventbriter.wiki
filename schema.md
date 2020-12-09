# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null                  |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `events`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `location`           | string    | not null                       |
| `longitude`          | float     |                                |
| `latitude`           | float     |                                |
| `event_type`         | string    | not null                       |
| `description`        | text      | not null                       |
| `organizer_id`       | integer   | not null, indexed, foreign key |
| `category_id`        | integer   | not null, indexed, foreign key |
| `start_date`         | datetime  | not null                       |
| `end_date`           | datetime  | not null                       |
| `timezone`           | string    | not null                       |
| `capacity`           | integer   |                                |
| `tickets_sold`       | integer   |                                |
| `status`             | string    | not null                       |
| `is_sold_out`        | boolean   |                                |
| `start_sales_date`   | datetime  |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `organizer_id` references `users`
+ `category_id` references `categories`
+ index on `organizer_id`
  
## `categories`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ index on `name, unique: true`

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |             
| `event_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `event_id` references `events`
+ index on `[:user_id, :event_id], unique: true`

## `tickets`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, foreign key          |             
| `event_id`        | integer   | not null, foreign key          |
| `name`            | string    | not null                       |
| `price`           | float     | not null                       |
| `currency`        | string    | not null                       |
| `quantity`        | integer   | not null                       |
| `tickets_sold`    | integer   |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `event_id` references `events`

## `purchased_tickets`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, foreign key          |             
| `ticket_id`       | string    | not null, foreign key          |
| `quantity`        | integer   | not null                       |

+ `user_id` references `users`  
+ `ticket_id` references `tickets`

## `keywords`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `tags`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `keyword_id`      | integer   | not null, indexed, foreign key |             
| `event_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `keyword_id` references `keywords`  
+ `event_id` references `categories`
+ index on `[:keyword_id, :event_id], unique: true`