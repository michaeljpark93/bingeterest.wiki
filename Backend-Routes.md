# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `binges`
* `GET /api/binges` - returns relevant binges (filtered by data/params)
* `GET /api/binges/:id` - returns binge
* `POST /api/binges` - creates a binge
* `PATCH /api/binges/:id` - edit a binge
* `DELETE /api/binges/:id` - remove a binge

### `boards`
* `GET /api/boards` - returns relevant boards (filtered by data/params)
* `GET /api/boards/:id` - returns board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - remove a board

### `follows`
* `POST /api/user/:user_id/follows` - follow a binger
* `DELETE /api/user/:user_id/follows` - unfollow a binger
