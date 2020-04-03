## HTML
- `GET` / `StaticPagesController#root`	

## API Endpoints

### User
|  Verb | URI Pattern  | Description  |
|---|---|---|
|  GET |  api/users/id | Fetch specific user info  |
|  POST | api/users  | Sign up  |

### Session
|  Verb | URI Pattern  | Description  |
|---|---|---|
|  POST | api/session  | Log in  |
|  DELETE | api/session  |  Log out |

### Task
|  Verb | URI Pattern  | Description  |
|---|---|---|
| POST  | api/task  | Create task  |
| GET  | api/task  | Fetch task   |
|  DELETE | api/task  | Delete task  |
|  PATCH | api/task  | Edit task  |

### Masker
|  Verb | URI Pattern  | Description  |
|---|---|---|
|  GET | api/maskers  | Fetch maskers with specified params  |
|  GET | api/maskers/id  | Fetch specific masker  |
|  POST | api/maskers  | Create masker  |

### Category
|  Verb | URI Pattern  | Description  |
|---|---|---|
| GET  | api/categorys  | Fetch categories  |