# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns the specific user information
* `POST /api/users` - user sign up
* `PATCH /api/users` - edit user info

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

### `comments`
* `GET /api/comments` - returns relevant comments (filtered by `data`/`params`)
* `get /api/comments/:id - returns comment
* `POST /api/comments` - create a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment






 