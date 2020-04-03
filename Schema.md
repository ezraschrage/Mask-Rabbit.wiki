# Database Schema

### Users
| Name            | Datatype | Details                   | Description            |
| --------------- | -------- | ------------------------- | ---------------------- | 
| id              | integer  | not null, primary         | User's id              |
| email           | string   | not null, indexed, unique | User's email address   |
| first_name      | string   | not null                  | User's first name      |
| last_name       | string   | not null                  | User's last name       |
| zip             | integer  | not null                  | User's zip code        |
| password_digest | string   | not null                  | User's password digest |
| session_token   | string   | not null, indexed, unique | User's session token   |
| created         | datetime | not null                  | Time user created      |
| updated         | datetime | not null                  | Time user last updated |

### Tasks
| Name           | Datatype | Details           | Description                      |
| -------------- | -------- | ----------------- | -------------------------------- |
| id             | integer  | not null, primary | Task's id                        |
| category_id    | integer  | not null          | Task's category id, joins category table |
| length_of_task | integer  | not null          | Task's projected time, in hours  |
| date           | integer  | not null          | Task's date                      |
| time           | string   | not null          | Task's start time                |
| per_hour       | integer  | not null          | Task's cost per hour to user     |
| user_id        | integer  | not null, indexed | Task's user, joins User id       |
| masker_id      | integer  | not null, indexed | Task's masker, joins Masker id   |
| description    | string   | not null          | Task's description               |
| start_address  | string   | not null          | Task's start address             |
| end_address    | string   |                   | Task's end address               |
| size           | string   | not null          | Task's size                      |
| vehicle_requirements | string | not null      | Task's vehicle requirements      |
| created        | datetime | not null          | Time task created                |
| updated        | datetime | not null          | Time task last updated           |

### Categories
| Name           | Datatype | Details           | Description                      |
| -------------- | -------- | ----------------- | -------------------------------- |
| id             | integer  | not null, primary | Category's id                    |
| name           | string   | not null          | Category's name                  |
| description    | string   | not null          | Short description of category    |
| created        | datetime | not null          | Time category created            |
| updated        | datetime | not null          | Time category last updated       |

### Masker_categories
| Name           | Datatype | Details           | Description                      |
| -------------- | -------- | ----------------- | -------------------------------- |
| id             | integer  | not null, primary | Masker category's id             |
| masker_id      | integer  | not null          | Masker's id, joins masker table  |
| category_id    | integer  | not null          | Category's id, joins category table |
| base_rate      | integer  | not null          | Masker's personal dollars per hour for this category |
| created        | datetime | not null          | Time category created            |
| updated        | datetime | not null          | Time category last updated       |

### Masker_days
| Name           | Datatype | Details           | Description                      |
| -------------- | -------- | ----------------- | -------------------------------- |
| id             | integer  | not null, primary | Masker day's id                  |
| masker_id      | integer  | not null          | Masker's id, joins Masker table  |
| start_time     | datetime | not null          | Masker's start availability      |
| end_time       | datetime | not null          | Masker's end availability        |
| created        | datetime | not null          | Time category created            |
| updated        | datetime | not null          | Time category last updated       |

### Masker
| Name                 | Datatype | Details                   | Description                                  |
| -------------------- | -------- | ------------------------- | -------------------------------------------- |
| id                   | integer  | not null, primary         | Masker's id                                  |
| user_id              | integer  | not null, indexed, unique | Masker's user profile, joins User id         |
| location             | string   | not null                  | Masker's location                            |
| bio                  | string   | not null                  | Masker's biography                           |
| created              | datetime | not null                  | Time masker created                          |
| updated              | datetime | not null                  | Time masker last updated                     |