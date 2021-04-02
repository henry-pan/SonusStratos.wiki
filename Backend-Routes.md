# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - return user info
* `POST /api/users` - create user account

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `tracks`
* `GET /api/tracks/:id` - returns a track
* `POST /api/tracks/` - post a track
* `DELETE /api/tracks/:id` - delete track
* `PATCH /api/tracks/:id` - update track info

### `comments`
* `GET /api/tracks/:trackId/comments` - get all comments on the track
* `POST /api/tracks/:trackId/comments` - post comment
* `DELETE /api/tracks/:trackId/comments/:commentId` - delete comment