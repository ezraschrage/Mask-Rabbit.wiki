# Database Schema

### Users
| Name            | Datatype | Details                   | Description
| --------------- | -------- | ------------------------- | ---------------------- | 
| id              | integer  | not null, primary         | User's id              |
| email           | string   | not null, indexed, unique | User's email address   |
| first_name      | string   | not null                  | User's first name      |
| last_name       | string   | not null                  | User's last name       |
| password_digest | string   | not null                  | User's password digest |
| session_token   | string   | not null, indexed, unique | User's session token   |
| created         | datetime | not null                  | Time user created      |
| updated         | datetime | not null                  | Time user last updated |

### Tasks
| Name      | Datatype | Description
| ----------- | ----------- | -- |
| id      | Title       |  not null, primary  |
| category   | Text        | not null |
| length_of_time   | Text        | not null |
| date   | Text        | not null |
| per_hour   | Text        | not null |
| user_id   | Text        | not null, indexed |
| tasker_id   | Text        | not null, indexed |
| description | Text        | not null |

### Tasker
| Name      | Datatype | Description
| ----------- | ----------- | -- |
| id     | Title       |  not null  |
| user_id   | Text        | not null, indexed, unique |
| location   | Text        | not null |
| available_times   | Text        | not null |
| available_categories   | Text        | not null |
| bio   | Text        | not null |