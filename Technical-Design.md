# Technical Design

Items marked with a * won't be developed in the first version.

## Interfaces

Ref: https://github.com/laravel/framework/blob/5.3/src/Illuminate/Auth/SessionGuard.php https://github.com/userfrosting/UserFrosting/blob/master/app/sprinkles/account/src/Authenticate/Authenticator.php

### Authenticator

`check()` - determine if the current user is authenticated


### Primary Authenticator (extends Authenticator)

`attempt($userIdentifier, $password)` - Attempt to authenticate a user
`guest()` - determine if the user is a guest (unauthenticated)
`login()` - process account login request
`logout()` - log a user out

### External Authenticator



### Secondary Authenticator

## Database Tables

### remembered_devices *

Stores the remembered devices for two factor authentication

| Field Name | Data Type | Description |
|:----------:|:---------:|:-----------:|
| device_id  | int       |             |
| account_id | int       |             |
| device_secret | string | A token to help identify it |
| last_login | timestamp | the last time this device was used to access this account |


### account_authentication_methods

Stores all of the configuration settings for each authentication method for each user.

| Field Name | Data Type | Description |
|:----------:|:---------:|:-----------:|