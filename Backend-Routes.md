# Backend Routes


## `session`
* `POST /api/session `- create a new session (log in).
* `DELETE /api/session` - delete current session (log out).

## `users`

* `GET /api/users/:id` - renders the show page (in json) with information about the user's profile (i.e. boards, following count, saved pins)
* `POST /api/users `- create a new user (sign up)
* `PATCH /api/users/:id `- edit current user profile


## `pins`

* `GET /api/pins/:id` - render show information for a specific pin
* `POST /api/pins `- create a new pin
* `POST /api/pins/:id/likes `- create a new like on the pin
* `PATCH /api/pins/:id` - update a specific pin
* `DELETE /api/pins/:id` - delete a specific pin

## `comments `
* `POST /api/pins/:id/comments `- create a new comment on pin
* `PATCH /api/pins/:id/comments/:commentId `- edit comment on pin
* `DELETE /api/pins/:id/comments/:commentId `- delete comment on pin

## `likes `
* `POST /api/pins/:id/likes `- create a new like on pin
* `DELETE /api/pins/:id/likes/:likeId `- delete like on pin
