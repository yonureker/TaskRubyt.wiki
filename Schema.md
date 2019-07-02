## `users`

* Includes both taskers and clients.

| column name     | data type | details                   |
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

## `tasks`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id  `             | integer   | not null, primary key |
| `description`      | text      | not null              |
| `category_id`      | integer   | not null              |
| `user_id`          | integer   | not null              |
| `tasker_id`        | integer   | not null              |
| `location`         | string    | not null              |
| `created_at`       | datetime  | not null              |
| `updated_at`       | datetime  | not null              |
| `completed`        | boolean   | default: false        |
| `vehicle_required` | boolean   | default: false      |
| `task_date`        | date      | not null            |
| `task_start_time`  | time      | not null            |

* `user_id`, `tasker_id` references `users`
* `category_id` references `categories`

## `categories`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id  `        | integer   | not null, primary key |
| `name`        | string    | not null              |


