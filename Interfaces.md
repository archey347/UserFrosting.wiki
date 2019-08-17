Ref: 
* https://github.com/laravel/framework/blob/5.8/src/Illuminate/Auth/SessionGuard.php 
* https://github.com/userfrosting/UserFrosting/blob/master/app/sprinkles/account/src/Authenticate/Authenticator.php

### Primary IdP Interface
#### Methods and Properties
+ `function attempt($userIdentifier, $password)` - Attempt to authenticate a user (returns an User Object)
+ `function logout()` - log a user out
+ `function getUser()` - get user info from 
+ `function getApi()` - get an API object for the external authenticator to interact with the external API directly (will return null if none available)
+ `function createUser($rawUser)` - create a user in the database for a given `rawUser` object - this allows for the programmer to add custom code. For example, they may want to assign a particular role if a condition is met. Returns the new user. (Will use the `$meta_data` variable)
+ `function doUsersMatch($dbUser, $rawUser)` - do the two users given match
+ `$identifyByEmail` - whether an identity can be proved by email via this method
+ `$identifyByUsername` - whether an identity can be proved by a username via this method

At the moment, the form validation is currently processed in the controller. As each authentication method may have different validation requirements, this will have to be taken care of inside each authenticator.

#### Config Options
+ `idp_specific` - any specific authenticator options e.g. RADIUS server details
+ `allow_new_users` - allow users that don't have a main UF account to login.

### External IdP Interface
+ `function redirect()` - redirect the user to the external site for authentication
+ `function verify($data)` - verify data recieved from the client with the external site (returns an authenticatedUser object)
+ `getLoginBtnTemplatePath()` - path to a template which can be included for the login button. The template path will be included with the `use` command in twig to allow for additional code/js/css dependancies to be added by extending blocks. 
+ `function getApi()` - get an API object for the external authenticator to interact with the external API directly (will return null if none available)
+ `function createUser($user, $rawUser)` - create a user in the database for a given `rawUser` object - this allows for the programmer to add custom code. For example, they may want to assign a particular role if a condition is met. Returns the new user.

#### Config Options
+ `idp_specific` - any specific identity provider options e.g. OAuth App ID & Key
+ `allow_new_users` - allow users that don't already have an account. Will create a new one if one doesn't exist
+ `allow_association` - allow for a traditional account to be associated with an external account