# Database Schema

### Users
| Name            | Datatype | Details                   | Description            |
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
| Name           | Datatype | Details           | Description                      |
| -------------- | -------- | ----------------- | -------------------------------- |
| id             | integer  | not null, primary | Task's id                        |
| category       | string   | not null          | Task's category                  |
| length_of_time | integer  | not null          | Task's projected completion time |
| date           | string   | not null          | Task's date                      |
| per_hour       | integer  | not null          | Task's cost per hour to user     |
| user_id        | integer  | not null, indexed | Task's user                      |
| tasker_id      | integer  | not null, indexed | Task's tasker                    |
| description    | string   | not null          | Task's description               |
| created        | datetime | not null          | Time task created                |
| updated        | datetime | not null          | Time task last updated           |

### Tasker
| Name                 | Datatype | Details                   | Description                                  |
| -------------------- | -------- | ------------------------- | -------------------------------------------- |
| id                   | Title    | not null, primary         | Tasker's id                                  |
| user_id              | Text     | not null, indexed, unique | Tasker's connected user profile              |
| location             | Text     | not null                  | Tasker's location                            |
| available_times      | Text     | not null                  | Tasker's available times from list           |
| available_categories | Text     | not null                  | Tasker's categories they are willing to work |
| bio                  | Text     | not null                  | Tasker's biography                           |
| created              | datetime | not null                  | Time tasker created                          |
| updated              | datetime | not null                  | Time tasker last updated                     |