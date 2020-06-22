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

* `GET` `/api/:user_id/boards` - Getting all the user's boards.
* `GET` `/api/:user_id/boards/:id` - Get a specific user's board.
* `POST` `/api/:user_id/boards` - Making a new board.
* `PATCH` `/api/:user_id/boards/:id` - Updating a board.
* `DELETE` `/api/:user_id/boards/:id` - Deleting a board.

## `lists`

* `GET` `/api/boards/:board_id/lists` - Getting all the board's lists
* `GET` `/api/boards/:board_id/lists/:id` - Get a specific list on the board.
* `POST` `/api/boards/:board_id/lists` - Making a new list.
* `PATCH` `/api/boards/:board_id/lists/:id` - Updating a list.
* `DELETE` `/api/boards/:board_id/lists/:id` - Deleting a list.

## `cards`

* `GET` `/api/lists/:list_id/cards` - Getting all the list's cards.
* `GET` `/api/lists/:list_id/cards/:id` - Get a specific card on a list.
* `POST` `/api/lists/:list_id/cards` - Making a new card.
* `PATCH` `/api/lists/:list_id/cards/:id` - Updating a card.
* `DELETE` `/api/lists/:list_id/cards/:id` - Deleting a card.

## `comments`

* `POST` `/api/cards/:card_id/:id` - Making a new comment.
* `DELETE` `/api/comments/:id` - Deleting a comment.

## `labels`

* `POST` `/api/:card_id/:id` - Making a new label.
* `DELETE` `/api/labels/:id` - Deleting a label.