### `users`
| Column | Data Type  | Details  |
|---|---|---|
|  id | int  | primary key, null:false |
|  `first name` |  string |  null:false |
|  `last name` |  string | null:false  |
|  `email` | string | null:false  |
|  `password_digest` | string  | null:false, index:true  |
|  `session_token` | string  | null:false, index:true  |
|  `is_tasker` | bool  | null:false  |
|  `zipcode` | int  |  null:false |
|  `task_type_ability` | string  |   |
|  `has_vehicle` | bool  |   |
|  `num_completed_tasks` | int  |   |
|  `num_reviews` | int  |   |
|  `rating` | int  |   |
|  `is_elite_tasker` | bool  |   |
|  `user_description` | text  |   |
|  `price` | float  |   |
|  `reviews` | int  |  joins table |
* has many tasks in `tasks`

### `tasks`
| Column | Data Type  | Details  |
|---|---|---|
|  id | int  | primary key, null:false |
|  `type` | string  | null:false  |
|  `date` |  date | null:false  |
|  `time` | time  | null:false  |
|  `location` | string  | null:false  |
|  `description` | string  | null:false  |
|  `task_duration` | bool  | default:false  |
|  `user_id` | int  | null:false, index: true  |
|  `tasker_id` | int | null:false, index: true  |
|  `completed` | bool  | default:false  |
* belongs to user in `users`
* belongs to tasker in `users`

### reviews (not sure if this will happen...)
| Column | Data Type  | Details  |
|---|---|---|
|  id | int  | primary key, null:false |
|  user_id | int  | null:false, index: true  |
|  tasker_id | int | null:false, index: true  |
|  review | text  | null:false  |
* belongs to user in `users`
* belongs to tasker in `users`