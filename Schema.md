## `users`
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index at `username`
* index at `session_token`
* has many `boards`
* has many `comments`
* has many `board_memberships`

## `boards`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| owner_id    | integer   | not null, indexed, foreign key |
| visibility  | boolean   | not null, default: true        |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `owner_id`
* belongs to `owner (user)`
* has many `lists`
* has many `board_members`

## `board_memberships`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| board_id    | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |

* index on `board_id`
* index on `user_id`
* belongs to `board`
* belongs to `user`


## `lists`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| board_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `board_id`
* belongs to `board`
* has many `cards`

## `cards`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| description | string    |                                |
| list_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `list_id`
* belongs to `list`
* has many `comments`
* has many `labels`
* has one `due_date`

## `comments`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| card_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `user_id`
* index on `card_id`
* belongs to `user`
* belongs to `card`

## `labels`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* has many `cards`

## `card_labels`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| card_id     | integer   | not null, indexed, foreign key |
| label_id    | integer   | not null, indexed, foreign key |

* index on `card_id`
* index on `label_id`
* belongs to `card`
* belongs to `label`