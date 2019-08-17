### primary_idps

Stores all of the configuration settings for each Primary Identity Provider. The `slug` is used to get corresponding configuration values from `config` files. 

| Field Name | Data Type | Description |
|:----------:|:---------:|:-----------:|
| id         | integer   | PK |
| slug       | string    | The slug of the authentication method used |


### external_idps

Stores the id and slug for each external authentication method. The slug is compared to configuration found in the `config` files. 

| Field Name | Data Type | Description |
|:----------:|:---------:|:-----------:|
| id         | integer   | PK |
| slug       | string    | The slug of the authentication method used |

### secondary_auths

Stores the id and slug for each secondary authentication method. The slug is compared to configuration found in the `config` files. 

| Field Name | Data Type | Description |
|:----------:|:---------:|:-----------:|
| id         | integer   | PK |
| slug       | string    | The slug of the secondary authentication method used |

### user_primary_idps

Joining table for `users` and `primary_idps` tables. Stores user-specific information for the Primary Identity Provider (`primary_idps`).

| Field Name      | Data Type | Description |
|:---------------:|:---------:|:-----------:|
| primary_idps_id | integer   | References `primary_idps.id` |
| user_id         | integer   | References `users.id` |
| external_id     | string    | a unique id for the user on the external IdP |
| options         | string    | JSON object of any user-specific options required (e.g. an encrypted password) |
| default         | boolean   | Is it the default authenticator (for Secondary Only) |

### user_external_idps

Joining table for `users` and `external_idps` tables. Stores user-specific information for the External Identity Provider (`external_idps`).

| Field Name       | Data Type | Description |
|:----------------:|:---------:|:-----------:|
| external_idps_id | integer   | References `external_idps.id` |
| user_id          | integer   | References `users.id` |
| external_id      | string    | a unique id for the user on the external IdP |
| options          | string    | JSON object of any user-specific options required |
| default          | boolean   | Is it the default authenticator (for Secondary Only) |

### user_secondary_auths

Joining table for `users` and `secondary_auths` tables. Stores user-specific information for this Secondary Authentication method (`secondary_auths`).

| Field Name        | Data Type | Description |
|:-----------------:|:---------:|:-----------:|
|secondary_auths_id | integer   | References `secondary_auths.id` |
| user_id           | integer   | References `users.id`|
| default           | boolean   | Is it the default authenticator |
| options           | string    | JSON object of any user-specific options required |

Technically, the password field that is currently in the users table should be moved to the options page, but this may cause backwards compatibility issues, and all of the password management stuff would have to change. Probably worth only moving this for UF v5, if at all.