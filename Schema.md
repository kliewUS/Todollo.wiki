# Users
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index at `username`
* index at `email`
* index at `session_token`
* has many `boards`
* has many `comments`
* has many `board_memberships`

# Boards
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| owner_id    | integer   | not null, indexed, foreign key |
| visibility  | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `owner_id`
* belongs to `owner (user)`
* has many `lists`
* has many `board_members`

# Board Membership (Join Table)
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| board_id    | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |

* index on `board_id`
* index on `user_id`
* belongs to `board`
* belongs to `user`


# Lists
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

# Cards
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| list_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `list_id`
* belongs to `list`
* has many `comments`
* has many `labels`
* has one `due_date`

# Comments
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

# Labels
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    |                                |
| card_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `card_id`
* belongs to `card`