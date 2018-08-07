# Backend Routes
## `HTML`
* GET / StaticPagesController#root
## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information of displayed stories and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `stories`
* `GET /api/stories` - returns relevant stories (filtered by data/params)
* `GET /api/stories/:id` - returns story
* `POST /api/stories` - creates a story
* `PATCH /api/stories/:id` - edit a story
* `DELETE /api/stories/:id` - remove a story
### `claps` 
* `GET /api/stories/:story_id/claps` - clap to the story
* `DELETE /api/stories/:story_id/claps` - unclap to the story
