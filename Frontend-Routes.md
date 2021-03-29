### `/`
#### Home page
This page redirects to the landing page if a user is logged in, or redirects to login or signup page
- `GET /` 
___

### USERS
#### Log in Modal
This modal displays a log in form
- `/`

#### Sign up page
This page displays a sign up form
- `/signup `
___

### `/groups`
#### Project Home Page
This page displays a page with groups
- `GET /groups`

### `/:groupId`
#### Page of Group{id}
This page displays the page of Group{Id} and associated details/comments
- `GET /:groupId`

### `/:groupId/:eventId`
#### Page of Event inside Group{id}
This page displays the page of Event{Id} and associated details/comments
- `GET /:groupId/:eventId`

