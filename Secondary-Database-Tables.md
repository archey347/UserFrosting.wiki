### user_secondary_auths

Joining table for `users` and `secondary_auths` tables. Stores user-specific information for this Secondary Authentication method (`secondary_auths`).

| Field Name        | Data Type | Description |
|:-----------------:|:---------:|:-----------:|
|secondary_auths_id | integer   | References `secondary_auths.id` |
| user_id           | integer   | References `users.id`|
| default           | boolean   | Is it the default authenticator |
| options           | string    | JSON object of any user-specific options required |
