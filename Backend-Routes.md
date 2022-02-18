# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - return all users
* `GET /api/users/:id` - returns the specific user information
* `POST /api/users` - user sign up
* `PATCH /api/users` - edit user info
* `DELETE /api/users/:id` - delete user

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

### `comments`
* `GET /api/comments/:id` - returns a specific comment
* `POST /api/videos/:video_id/comments` - create a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment

### `videos`
* `GET /api/videos` - return all videos
* `GET /api/videos/:id` - returns a video
* `POST /api/videos` - create a video
* `DELETE /api/videos/:id` - delete a video

### `views`
* `GET /api/videos/:video_id/views` - views for a specific video

### `video_likes`
* `POST /api/videos/:video_id/likes` - like a video
* `DELETE /api/video_likes/:id` - delete a like on a video







 