# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - For use with Search only, retrieve profiles that match
* `GET /api/users/:id` - User show page information
* `POST /api/users` - Create account
* `PATCH /api/users/:id` - Update account
* `DESTROY /api/users/:id` - Delete account

### `session`
* `POST /api/session` - Log in
* `DESTROY /api/session` - Log out

### `user likes`
* `GET /api/users/:id/:likeable-type`
* `POST /api/users/:id/:likeable-type`

### `likes`
* `DESTROY /api/:likeable-type/:id`

### `artists`
* `GET /api/artists/:id`
* `POST /api/artists`

### `albums`
* `GET /api/albums/:id`
* `POST /api/albums/`

### `tracks`
* `GET /api/tracks/:id` - Response of track's album
* `POST /api/tracks`