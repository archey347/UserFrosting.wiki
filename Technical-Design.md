Items marked with a * won't be developed in the first version.

## Logging in Steps
The one on the left is for when using the primary authenticators, and the one on the right is for when using the secondary authenticators.

![logo](https://raw.githubusercontent.com/archey347/userfrosting-stuff/master/Untitled%20Diagram.png)

## Classes
### AbstractAuthenticationHandler

`function login($auth_slug, $external_id)` - logs a user in

### PrimaryAuthenticationHandler (extends AbstractAuthenticationHandler)

`handle($userIdentity, $userPassword, $rememberMe = false)` - handle a login form (will be called from controller)

### ExternalAuthenticationHandler (extends AbstractAuthenticationHandler)

`handle($dataFromClient, $auth_slug)` - handle the callback from an external authentication source (will be called from controller)

## Controllers
+ `AccountController` - handles CRUD for normal UF users, and also handling the login form (**should login form be moved to a different controller?**).
+ `ExternalAuthController` - Handles redirects to and callbacks from external sources.

## Interfaces

Ref: https://github.com/laravel/framework/blob/5.3/src/Illuminate/Auth/SessionGuard.php https://github.com/userfrosting/UserFrosting/blob/master/app/sprinkles/account/src/Authenticate/Authenticator.php

### Primary Authenticator
#### Methods and Properties
+ `function attempt($userIdentifier, $password)` - Attempt to authenticate a user (returns an AuthenticatedUser Object)
+ `function logout()` - log a user out
+ `$identifyByEmail` - whether an identity can be proved by email via this method
+ `$identifyByUsername` - whether an identity can be proved by a username via this method

#### Config Options
`authenticator_specific` - any specific authenticator options e.g. RADIUS server details
`allow_new_users` - allow users that don't have a main UF account to login.
`new_user_profile` - default set of options that users from this authentication method should be setup with (e.g. roles)

#### Default to come with UF

+ Database username/password combo

### External Authenticator
+ `function redirect()` - redirect the user to the external site for authentication
+ `function verify($data)` - verify data recieved from the client with the external site (returns an authenticatedUser object)
+ _Some method of generating a "login with ..." button on the login page_ - Possibly through a twig function

#### Config Options
`authenticator_specific` - any specific authenticator options e.g. RADIUS server details
`allow_new_users` - allow users that don't already have an account. Will create a new one if one doesn't exist
`allow_association` - allow for a traditional account to be associated with an external account
`new_user_profile` - default set of options that users from this authentication method should be setup with (e.g. roles)

#### Default to come with UF

+ Basic Hybridauth authenticator

### Secondary Authenticator
+ `$allowMultiple` - Whether to allow multiple instances of this authenticator on one account



#### Config Options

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

The slug of each authentication method used will be defined in the configuration, so a bakery tool might be required to rename all of the entries in this table if the slug for an authentication method is changed. 

| Field Name | Data Type | Description |
|:----------:|:---------:|:-----------:|
| auth_slug  | string    | The slug of the authentication method used  |
| external_id | string | A unique id for the user on the external site |
| account_id | integer | The account id this auth method is associated with |
| options | string | JSON object of any user-specific options required |
| default | boolean | Is it the default authenticator (for Secondary Only) |
