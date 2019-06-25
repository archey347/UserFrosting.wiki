Items marked with a * won't be developed in the first version.

IdP - Identity Provider

## Classes
### Authenticator
This is UF's original authenticator class, but with a few added extras. By re-using old code, it should help to maintain backward compatibility

#### `attemptPrimary($userIdentity, $userPassword, $rememberMe = false)`
+ `$userIdentity` - username/email from the login form
+ `$userPassword` - password from the login form
+ `$rememberMe` - whether the user has enabled remember me.

Handle a login form (will be called from account controller). If the user does not exist as a standard.

It will try each primary identity provider which has been configured. If authentication is successful, the identity provider will return a user object.

It will throw an error an create an alert message if it fails, or will return a user if successful.

If there is an error, an exception will be thrown, and on success a user will be returned.

#### `attemptExternal($dataFromExternal, $idp_slug)`
+ `$dataFromExternal` - data from the external site which can be used to verify the identity
+ `$idp_slug` - the external identity provider to use
Handle the callback from an external authentication source (will be called from  external account controller)

#### `attemptSecondary($dataFromClient, $idp_slug)`
+ `$dataFromExternal` - data from the 2FA site
+ `$idp_slug` - the external identity provider to use

Handle a 2FA form request. It must fail if the first level of authentication hasn't been tested. (Although there should be an authGuard on the 2FA routes anyway)

#### `findUser($user, $createIfNotExists)`

Find a user based on information given by a primary or external identity provider. If a user doesn't exist, then a new one will get created, if allowed by the `$createIfNotExists` parameter.

#### `login($user, $rememberMe = NULL)`
+ `$user` - the user to assume identity for
+ `$rememberMe` - has the user enabled rememberMe

Attempt to assume a user's identity. If 2 Factor authentication is enabled, then the user's identity can only be partially assumed (unless fully is true).

#### `hasExpired()`



#### `loginSecondary()`

Login a user after 2 factor authentication - this will fully assume a user's identity



## Controllers
+ `AccountController` - handles CRUD for normal UF users.
+ `AuthenticationController` - handles the login page, and login submit. This will also include the forgot your password/resend account verification email.
  + `/account/sign-in` - sign in page
  + `/account/login` - handle login page
  + `/account/forgot-password` - forgot password page (POST - handle form)
  + `/account/resend-verification` - resend verification email
+ `ExternalAccountController` - Handles redirects to and callbacks from external sources.
  + `/external_auth/{auth_slug}/redirect` - redirect a user to the external source
  + `/external_auth/{auth_slug}/callback` - the callback url from the external authentication site
+ `SecondaryAuthController` - Handles any 2 factor authentication routes/pages
  + `/checkpoint/` - select a 2FA method
  + `/checkpoint/{auth_slug}` - form for specific 2FA method
  + `/api/checkpoint/{auth_slug}/authenticate` - process a form request for 2FA

## Interfaces

Ref: https://github.com/laravel/framework/blob/5.3/src/Illuminate/Auth/SessionGuard.php https://github.com/userfrosting/UserFrosting/blob/master/app/sprinkles/account/src/Authenticate/Authenticator.php

### Primary IdP Interface
#### Methods and Properties
+ `function attempt($userIdentifier, $password)` - Attempt to authenticate a user (returns an User Object)
+ `function logout()` - log a user out
+ `function getUser()` - get user info from 
+ `function getApi()` - get an API object for the external authenticator to interact with the external API directly (will return null if none available)
+ `$identifyByEmail` - whether an identity can be proved by email via this method
+ `$identifyByUsername` - whether an identity can be proved by a username via this method

At the moment, the form validation is currently processed in the controller. As each authentication method may have different validation requirements, this will have to be taken care of inside each authenticator.

#### Config Options
+ `idp_specific` - any specific authenticator options e.g. RADIUS server details
+ `allow_new_users` - allow users that don't have a main UF account to login.
+ `new_user_profile` - default set of options that users from this authentication method should be setup with (e.g. roles)

### External IdP Interface
+ `function redirect()` - redirect the user to the external site for authentication
+ `function verify($data)` - verify data recieved from the client with the external site (returns an authenticatedUser object)
+ `getLoginBtnTemplatePath()` - path to a template which can be included for the login button. The template path will be included with the `use` command in twig to allow for additional code/js/css dependancies to be added by extending blocks. 
+ `function getApi()` - get an API object for the external authenticator to interact with the external API directly (will return null if none available)

#### Config Options
+ `idp_specific` - any specific identity provider options e.g. OAuth App ID & Key
+ `allow_new_users` - allow users that don't already have an account. Will create a new one if one doesn't exist
+ `allow_association` - allow for a traditional account to be associated with an external account
+ `new_user_profile` - default set of options that users from this authentication method should be setup with (e.g. roles)

### Secondary IdP Interface
+ `$allowMultiple` - Whether to allow multiple instances of this IdP on one account
+ `function attempt($user, $formData)` - attempt a 2FA authentication request
+ `function pageForm($request, $response)` - Load secondary authentication page
+ `function getApi()` - get an API object for the external authenticator to interact with the external API directly (will return null if none available)

#### Config Options

## Session variables
* `current_user_id` - the user id of a part of fully authenticated user
* `fully_authenticated` - has the user been **fully** authenticated  

## 2FA session handling
### Authorization checks

A change will have to be made to the authorizer's `checkAccess` function to make sure the user is fully authenticated.

A function will be added to the user object which checks whether the user is fully authenticated. That way, the authorizer can easily check whether the user is fully authenticated.

If we were to program it so that it will return a user when the `currentUser` service is called even if the user is only partially authenticated, it may lead to a security vunerability in some circumstances, such as below.

#### Example
```php
// Check the user is logged in
$user = $this->ci->currentUser;

if(!$user) {
    // Throw error if not logged in
    throw new ForbiddenException();
}

// Continue on with task....
```

This would mean that the process would not be stopped even if the user is only partially authenticated. Unfortunutly there's no way to cast an object as boolean in PHP.

The best way to get around this is to have a secondary service called `partialUser` which returns a user only if they are partially authenticated, and have `currentUser` PHP only return a user when they are fully authenticated.

## Services

### `redirect.onLogin`
This service will have to be changed so that it checks if 2FA is required, and redirects to the 2FA page as nescessary. The handling of the redirect paramater on the login page would also have to be moved server side, as it needs to be remembered to redirect the user if the 2FA is sucessful.

This redirect service will also be used when any external or 2FA is completed.

## Slim Middleware

### `authGuard`

This will allow for routes to be protected against users who are not logged in. If they are not logged in, then they will be redirected to the login page. If only have been partly authenticated (i.e. they also need to secoondary authentication) then they will be redirected to the secondary authenticated page.

### `partialAuthGuard`

This will protect pages against users who are not fully authenticated. This will be used with any 2FA pages which the user may interact with before completing the 2FA process.

This will also prevent users who are fully authenticated for accessing these pages.

## Database Tables

### remembered_devices *

Stores the remembered devices for two factor authentication - will need to be linked somewhow to the current remember me function

| Field Name | Data Type | Description |
|:----------:|:---------:|:-----------:|
| device_id  | int       |             |
| account_id | int       |             |
| device_secret | string | A token to help identify it |
| last_login | timestamp | the last time this device was used to access this account |


### account_identity_providers

Stores all of the configuration settings for each identity provider for each user.

The slug of each identity provider will be defined in the configuration, so a bakery tool might be required to rename all of the entries in this table if the slug for an authentication method is changed.

| Field Name | Data Type | Description |
|:----------:|:---------:|:-----------:|
| idp_slug  | string    | The slug of the authentication method used  |
| external_id | string | A unique id for the user on the external site |
| account_id | integer | The account id this auth method is associated with |
| options | string | JSON object of any user-specific options required |
| default | boolean | Is it the default authenticator (for Secondary Only) |

Technically, the password field that is currently in the users table should be moved to the options page, but this may cause backwards compatability issues.
