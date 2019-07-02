## `users`

* Includes both taskers and clients.

| column ame     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`                 | integer   | not null, primary key      |
| `email`              | string    | not null, indexed, unique  |
| `first_name`         | string    | not null                   |
| `last_name`          | string    | not null                   |
| `zip_code`           | integer   | not null                   |
| `password_digest`    | string    | not null                   |
| `session_token`      | string    | not null, indexed, unique  |
| `created_at`         | datetime  | not null                   |
| `updated_at`         | datetime  | not null                   |
| `is_tasker`          | boolean   | not null, default :false   |
| `hourly_rate`        | integer   |                            |
| `has_vehicle`        | boolean   | default: false             |
| `tasker_description` | text      |                            |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `tasks`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id  `             | integer   | not null, primary key              |
| `description`      | text      | not null                           |
| `category_id`      | integer   | not null, indexed, foreign_key     |
| `user_id`          | integer   | not null, indexed, foreign_key     |
| `tasker_id`        | integer   | not null, indexed, foreign_key     |
| `location`         | string    | not null                           |
| `created_at`       | datetime  | not null                           |
| `updated_at`       | datetime  | not null                           |
| `completed`        | boolean   | default: false                     |
| `vehicle_required` | boolean   | default: false                     |
| `task_date`        | date      | not null                           |
| `task_start_time`  | time      | not null                           |

* index on `category_id`, foreign key 
* `category_id` references `categories`
* index on `user_id` and `tasker_id`, foreign keys
* `user_id` and `tasker_id` references `users`

## `categories`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id  `        | integer   | not null, primary key |
| `name`        | string    | not null              |
| `created_at`  | datetime  | not null              |
| 'updated_at'  | datetime  | not null              |

