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
| length_of_task | integer  | not null          | Task's projected completion time |
| start_time     | string   | not null          | Task's start time                |
| date           | string   | not null          | Task's date                      |
| per_hour       | integer  | not null          | Task's cost per hour to user     |
| user_id        | integer  | not null, indexed | Task's user                      |
| masker_id      | integer  | not null, indexed | Task's masker                    |
| description    | string   | not null          | Task's description               |
| created        | datetime | not null          | Time task created                |
| updated        | datetime | not null          | Time task last updated           |

### Masker
| Name                 | Datatype | Details                   | Description                                  |
| -------------------- | -------- | ------------------------- | -------------------------------------------- |
| id                   | Title    | not null, primary         | Masker's id                                  |
| user_id              | Text     | not null, indexed, unique | Masker's connected user profile              |
| location             | Text     | not null                  | Masker's location                            |
| available_times      | Array    | not null                  | Masker's available times                     |
| available_categories | Array    | not null                  | Masker's categories they are willing to work |
| bio                  | Text     | not null                  | Masker's biography                           |
| created              | datetime | not null                  | Time masker created                          |
| updated              | datetime | not null                  | Time masker last updated                     |