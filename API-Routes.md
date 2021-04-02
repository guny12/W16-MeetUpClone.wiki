# `API-Routes`
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
______
### `/api/users`
- Signup: `POST`  `/api/users`

______
### `/api/session`
- Login: `POST`  `/api/session`
- Logout: `DELETE`  `/api/session`
- Get Current Session: `GET`  `/api/session`

______
### `/api/groups`
- Get Joined and UnJoined Groups: `GET` `/api/groups`
- Join a Group `Post`  `/api/groups`

_____
### `/api/events`
- Get Joined and UnJoined Events: `GET` `/api/events`
- Join a Event `Post`  `/api/events`
______
### `/api/:groupid`
- Get a single Group: `GET` `/api/:groupid`
- Create a Group: `POST`  `/api/:groupid`
- Edit a Group: `PUT/PATCH`  `/api/:groupid`
- Delete a Group: `DELETE`  `/api/:groupid`

______
### `/api/:groupId/:eventId`
- Get a single Event:  `GET` `/api/:groupId/:eventId`
- Create a Event: `POST` `/api/:groupId/:eventId`
- Edit a Event: `PUT/PATCH` `/api/:groupId/:eventId`
- Delete a Event: `DELETE` `/api/:groupId/:eventId`

______
### `/api/comments`
- Get Comments: `Get` `/api/comments`
- Create a Comment: `POST` `/api/comments`
- Edit a Comment: `PUT/PATCH` `/api/comments/:id`
- Delete a Comment: `DELETE` `/api/comments/:id`
