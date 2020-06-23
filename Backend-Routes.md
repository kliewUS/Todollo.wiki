# HTML
* `GET` `/` `StaticPagesController#root`
# API Endpoints
## `users`

* `GET` `/api/users/:id` - Getting user's profile
* `POST` `/api/users` - Signing in user

## `session`

* `POST` `/api/session` - Logging in user.
* `DELETE` `/api/session` - Logging out user.

## `boards`

* `GET` `/api/users/:user_id/boards` - Getting all the user's boards.
* `GET` `/api/boards/:id` - Shows a specific board from a user's boards.
* `POST` `/api/boards` - Making a new board.
* `PATCH` `/api/boards/:id` - Updating a board.
* `DELETE` `/api/boards/:id` - Deleting a board.

## `lists`

* `GET` `/api/boards/:board_id/lists` - Getting all the board's lists
* `GET` `/api/lists/:id` - Show a specific list on the board.
* `POST` `/api/lists` - Making a new list.
* `PATCH` `/api/lists/:id` - Updating a list.
* `DELETE` `/api/lists/:id` - Deleting a list.

## `cards`

* `GET` `/api/lists/:list_id/cards` - Getting all the list's cards.
* `GET` `/api/cards/:id` - Show a specific card on a list.
* `POST` `/api/cards` - Making a new card.
* `PATCH` `/api/cards/:id` - Updating a card.
* `DELETE` `/api/cards/:id` - Deleting a card.

## `comments`

* `POST` `/api/comments/:id` - Making a new comment.
* `DELETE` `/api/comments/:id` - Deleting a comment.

## `labels`

* `POST` `/api/labels/:id` - Making a new label.
* `DELETE` `/api/labels/:id` - Deleting a label.