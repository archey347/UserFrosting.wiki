Items marked with a * won't be developed in the first version.

## Logging in Steps
The one on the left is for when using the primary authenticators, and the one on the right is for when using the secondary authenticators.

![logo](https://raw.githubusercontent.com/archey347/userfrosting-stuff/master/Untitled%20Diagram.png)

## Interfaces

Ref: https://github.com/laravel/framework/blob/5.3/src/Illuminate/Auth/SessionGuard.php https://github.com/userfrosting/UserFrosting/blob/master/app/sprinkles/account/src/Authenticate/Authenticator.php

### Primary Authenticator
+ `check()` - determine if the current user is authenticated
+ `attempt($userIdentifier, $password)` - Attempt to authenticate a user
+ `guest()` - determine if the user is a guest (unauthenticated)
+ `login()` - process account login request
+ `logout()` - log a user out
+ `identifyByEmail` - whether an identity can be proved by email
+ `identifyByUsername` - whether an identity can be proved by a username

#### Default to come with UF

+ Database username/password combo

### External Authenticator

#### Default to come with UF

+ Basic Hybridauth authenticator

### Secondary Authenticator

## Parent code
This outlines what will interact with the different types of authenticators.

For each type of authenticator, there will be an authenticationHandler, which will take the credentials from UF, and set up the authenticators (from the configuration), and then pass the data to them.

### Primary


### External
### Secondary


## Remember Me handling

The remember me checkbox on the login page will be handled the same as it is directly linked with a UF account. However, it might be useful to have the ability to disable the feature for particular authenticators.

At the moment it is handled in the Authenticator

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