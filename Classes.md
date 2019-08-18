### `rawUser`

Returned by any external/primary IdP if authentication is successful.

#### Properties
* `$id` -  a unique id of the user that is specific to the idp which it came from - this could be an integer some unique string
* `$idp_type` - the type of idp this user came from
* `$idp_slug` - the slug of the idp this user came from
* `$meta_data` - any other details about the user to be stored. This can then be used if a new user needs to be created, so that another API request isn't required.

### `Authenticator`
This is UF's original authenticator class, but with a few added extras. By re-using old code, it should help to maintain backward compatibility

#### `attemptPrimary($userIdentity, $userPassword, $rememberMe = false)`
+ `$userIdentity` - username/email from the login form
+ `$userPassword` - password from the login form
+ `$rememberMe` - whether the user has enabled remember me.

Handle a login form (will be called from account controller). If the user does not exist as a standard.

It will try each primary identity provider which has been configured. If authentication is successful, the identity provider will return a `rawUser` object.

It will throw an error an create an alert message if it fails, or will return a user if successful.

If there is an error, an exception will be thrown, and on success a user will be returned.

#### `attemptExternal($dataFromExternal, $idp_slug)`
+ `$dataFromExternal` - data from the external site which can be used to verify the identity
+ `$idp_slug` - the external identity provider to use
Handle the callback from an external authentication source (will be called from the external account controller)

If authentication is successful, the identity provider will return a `rawUser` object.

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

#### `function doUsersMatch($dbUser, $rawUser)` 
Does the two users given match? This will load the IdP object and use it's doUsersMatch function to return a result.

#### `loginSecondary()`

Login a user after 2 factor authentication - this will fully assume a user's identity

### `IdentityProviderManager`

Handles Identity Provider related tasks such as getting IdP configurations. This class will be instantiated by the `identityProviders` service.