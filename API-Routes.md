# `API-Routes`
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### `/api/session`
- Login: `POST /api/session`
- Signup `POST /api/users`
- Get Current Session `GET /api/session`
- Logout: `DELETE /api/session`


### `/api/group`
- `POST /api/groups`
- `PUT/PATCH /api/:groupid`
- `DELETE /api/:groupid`

### `/api/Events`
- `POST /api/:groupid/`
- `PUT/PATCH /api/tasks/:id`
- `DELETE /api/tasks/:id`

### `/api/notes`
- `POST /api/notes`
- `PUT/PATCH /api/notes/:id`
- `DELETE /api/notes/:id`
