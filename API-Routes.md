# `API-Routes`
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### `/api/users`
- Signup: `POST /api/users`

### `/api/session`
- Login: `POST /api/session`
- Logout: `DELETE /api/session`
- Get Current Session: `GET /api/session`

### `/api/groups`
- `GET /api/groups`
- `POST /api/groups`

### `/api/:groupid`
- `GET /api/:groupid`
- `PUT/PATCH /api/:groupid`
- `DELETE /api/:groupid`

### /api/:groupId/:eventId`
- `GET /api/:groupId/:eventId`
- `POST /api/:groupId/:eventId`
- `PUT/PATCH /api/:groupId/:eventId`
- `DELETE /api/:groupId/:eventId`

### `/api/comments`
- `POST /api/comments`
- `PUT/PATCH /api/comments/:id`
- `DELETE /api/comments/:id`
