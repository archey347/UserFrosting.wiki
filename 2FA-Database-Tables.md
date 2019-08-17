### secondary_auths

Stores the id and slug for each secondary authentication method. The slug is compared to configuration found in the `config` files. 

| Field Name | Data Type | Description |
|:----------:|:---------:|:-----------:|
| id         | integer   | PK |
| slug       | string    | The slug of the secondary authentication method used |

### user_secondary_auths

Joining table for `users` and `secondary_auths` tables. Stores user-specific information for this Secondary Authentication method (`secondary_auths`).

| Field Name        | Data Type | Description |
|:-----------------:|:---------:|:-----------:|
|secondary_auths_id | integer   | References `secondary_auths.id` |
| user_id           | integer   | References `users.id`|
| default           | boolean   | Is it the default authenticator |
| options           | string    | JSON object of any user-specific options required |
