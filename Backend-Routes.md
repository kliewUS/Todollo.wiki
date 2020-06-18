# HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
## `users`

* `GET` `/api/users/:id` - Getting user's profile
* `POST` `/api/users` - Signing in user

## `session`

* `POST` `/api/session` - Logging in user
* `DELETE` `/api/session` - Logging out user

## `boards`

* `GET` `/api/:user_id/boards` - Getting all the user's boards
* `GET` `/api/:user_id/boards/:id` - Get a specific user's board
* `POST` `/api/:user_id/boards` - Making a new board.
* `PATCH` `/api/:user_id/boards/:id` - Updating a board
* `DELETE` `/api/:user_id/boards/:id` - Deleting a board

## `lists`

* `GET` `/api/boards/:board_id/lists` - Getting all the board's lists
* `GET` `/api/boards/:board_id/lists/:id` - Get a specific list
* `POST` `/api/boards/:board_id/lists` - Making a new list.
* `PATCH` `/api/boards/:board_id/lists/:id` - Updating a list
* `DELETE` `/api/boards/:board_id/lists/:id` - Deleting a list


## `cards`

* `GET` `/api/:list_id/cards` - Getting all the list's cards
* `GET` `/api/:list_id/cards/:id` - Get a specific card
* `POST` `/api/:list_id/cards` - Making a new card.
* `PATCH` `/api/:list_id/cards/:id` - Updating a card
* `DELETE` `/api/:list_id/cards/:id` - Deleting a card

## `comments`

* `GET` `/api/:list_id/cards` - Getting all the list's cards
* `GET` `/api/:list_id/cards/:id` - Get a specific card
* `POST` `/api/:list_id/cards` - Making a new card.
* `PATCH` `/api/:list_id/cards/:id` - Updating a card
* `DELETE` `/api/:list_id/cards/:id` - Deleting a card

## `labels`


* `GET` `/api/:list_id/cards` - Getting all the list's cards
* `GET` `/api/:list_id/cards/:id` - Get a specific card
* `POST` `/api/:list_id/cards` - Making a new card.
* `PATCH` `/api/:list_id/cards/:id` - Updating a card
* `DELETE` `/api/:list_id/cards/:id` - Deleting a card