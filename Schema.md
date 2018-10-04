
## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `      | string    | not null, indexed, unique
`first_name` | string    | not null
`last_name`   | string    | not null
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique


## `groups`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title  `      | string    | not null
`location` | integer    | not null
`last_name`   | string    | not null
`body` | text    | not null
`category`   | string    | not null, indexed, unique

## `events`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title  `      | string    | not null
`location` | integer    | not null
`last_name`   | string    | not null
`body` | text    | not null
`date`   | date    | not null
`group_id`   | integer    | not null, index
`user_id`   | integer    | not null, index

## `comments`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`body` | text    | not null
`group_id`   | integer    | not null, index
`event_id`   | integer    | not null, index

## `join_groups`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`group_id`   | integer    | not null, index
`user_id`   | integer    | not null, index

## `rsvps`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`event_id`   | integer    | not null, index
`user_id`   | integer    | not null, index


