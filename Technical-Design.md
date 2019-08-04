Items marked with a * won't be developed in the first version.

## Definitions

IdP - Identity Provider
## Flowchart
![flowchart](https://raw.githubusercontent.com/archey347/userfrosting-stuff/master/UFAuth2.png)

## Classes
### `rawUser`

This will get returned by any external/primary idp if authentication is successful.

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

## Controllers
+ `AccountController` - handles CRUD for normal UF users.
+ `AuthenticationController` - handles the login page, and login submit. This will also include the forgot your password/resend account verification email. If this gets implemented in UF v4, there will be redirects to support the legacy routes. (Also by using routes for the new system I can still use the old auth system side by side for a while for testing)
  + `/account/auth/primary` - sign in page
  + `/account/auth/primary/login` - handle login page
  + `/account/auth/primary/forgot-password` - forgot password page (POST - handle form)
  + `/account/resend-verification` - resend verification email
+ `ExternalAuthController` - Handles redirects to and callbacks from external sources.
  + `/account/auth/external/{auth_slug}/redirect` - redirect a user to the external source
  + `/account/auth/external/{auth_slug}/callback` - the callback url from the external authentication site
+ `SecondaryAuthController` - Handles any 2 factor authentication routes/pages
  + `/account/auth/secondary` - select a 2FA method
  + `/account/auth/secondary/setup` - page where they can select a 2FA method to setup
  + `/account/auth/secondary/{auth_slug}` - form for specific 2FA method
  + `/account/auth/secondary/{auth_slug}/authenticate` - process a form request for 2FA

## Interfaces

Ref: https://github.com/laravel/framework/blob/5.8/src/Illuminate/Auth/SessionGuard.php https://github.com/userfrosting/UserFrosting/blob/master/app/sprinkles/account/src/Authenticate/Authenticator.php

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
+ `function createUser($rawUser)` - create a user in the database for a given `rawUser` object - this allows for the programmer to add custom code. For example, they may want to assign a particular role if a condition is met. Returns the new user.(Will use the `$meta_data` variable)

#### Config Options
+ `idp_specific` - any specific identity provider options e.g. OAuth App ID & Key
+ `allow_new_users` - allow users that don't already have an account. Will create a new one if one doesn't exist
+ `allow_association` - allow for a traditional account to be associated with an external account

### Secondary IdP Interface
+ `$allowMultiple` - Whether to allow multiple instances of this IdP on one account
+ `function attempt($user, $formData)` - attempt a 2FA authentication request
+ `function pageForm($request, $response)` - Load secondary authentication page
+ `function getApi()` - get an API object for the external authenticator to interact with the external API directly (will return null if none available)
+ `getSetupUrl()` - the url to start setting up this particular idp for a user

#### Config Options

## Session variables
* `account.current_user_id` - the user id of a part of fully authenticated user
* `account.fully_authenticated` - has the user been **fully** authenticated 

The session keys will be configurable in the config like before

## 2FA session handling
### Authorization checks

To prevent authorizer checks from passing when the user is only partially logged in, the `currentUser` service must only return a user when they are fully authenticated.

However, the secondary controllers and IdPs require some method of knowing what user is trying to log in. There will be a new `partialUser` service which returns a user only if they are partially authenticated, and have `currentUser` PHP only return a user when they are fully authenticated. That way, if the `checkAccess` function is used, it will fail if the user is not fully logged in.

You could argue that this shouldn't matter as the `authGuard` middleware should protect against people who are not fully logged in, but a programmer may forget to add the middleware to the route, so it would be useful to have this secondary catch.

When 2FA is completed, the controller should all the `redirect.onLogin` service to redirect the user to the appropriate place.

## Setting Up 2FA (from the User's Perspective)

Each secondary authentication method will be responsible for providing a page (or pages) to setup the secondary authentication method. This will be done through special controllers and routes specific for each authentication method.

The only standardized part is that there must be a single route which the user can be redirected to in order to start the setup process. For example, for one time passwords, the route a user would go to to setup 2FA for this method would be `/account/authentication/secondary/otp/setup`. Then any other required setup pages would be inside this directory.



## Identity Providers

Each identity provider will be defined as a class, implementing either a primary, secondary or external identity provider interface. 

There will then be an identity provider service which allows for an identity provider to be get() by slug, as defined in the configuration.
## Services

### `identityProviders`

It will get any idp from a slug.

* `getPrimary($slug)`
* `getExternal($slug)`
* `getSecondary($slug)`

### `redirect.loginSecondary`

Redirect the user to their default secondary authentication method (/ most used?)

### `redirect.secondaryAuthSetup`

Redirect the user to setup secondary authentication 

### `redirect.onLoginComplete`

Redirect the user to either the dashboard or to the redirect originally given by the `redirect` GET parameter. (This would have to be stored in the session)

Here is a sample from HIBP integration I have been working on. 


***EXAMPLE***

`ServicesProvider.php`
```
        /*
         * Returns a callback that handles setting the `UF-Redirect` header to the password-reset-required page.
         *
         * @return callable
         */
        $container['redirect.passwordReset'] = function ($c) {
            /*
             * Returns a callback that handles setting the `UF-Redirect` header to the password-reset-required page.
             * @param  \Psr\Http\Message\ServerRequestInterface $request
             * @param  \Psr\Http\Message\ResponseInterface      $response
             * @param  array                                    $args
             * @return \Psr\Http\Message\ResponseInterface
             */
            return function (Request $request, Response $response, array $args) use ($c) {
                return $response->withHeader('UF-Redirect', $c->router->pathFor('password-reset-required'));
            };
        };
```
And then in the controller: 

```
        if ($passwordSecurity->checkPasswordResetRequired($currentUser)) {
// ...
            $redirect = $this->ci->get('redirect.passwordReset');

            return $redirect($request, $response, $args);
        }
```

## Slim Middleware

### `authGuard`

This will allow for routes to be protected against users who are not logged in. If they are not logged in, then they will be redirected to the login page. If only have been partly authenticated (i.e. they also need to secoondary authentication) then they will be redirected to the secondary authenticated page.

### `partialAuthGuard`

This will protect pages against users who are not fully authenticated. This will be used with any 2FA pages which the user may interact with before completing the 2FA process.

This will also prevent users who are fully authenticated for accessing these pages.

## Configuration

```JSON
{
    "identity_providers" : {
            "plugin_type" : {
                "__comment" : "The item defined first will have the highest priority",
                "slug_name" : {
                    "class_name" : "UserFrosting\\Sprinkle\\ExampleSprinkle\\IdentityProvider\\PluginType\\AuthenticatorClassName",
                    "pretty_name": "Human readable name here",
                    "description": "Description to put under the pretty name",
                    "options" : {
                        "option1" : "Additional Settings Go Here"
                    }
                }
            }
        }
    }
}
```

#### Example

```JSON
{
    "identity_providers" : {
            "primary" : {
                "database" : {
                    "class_name" : "DatabaseAuthenticator"
                },
                "ldap" : {
                    "class_name": "UserFrosting\\Sprinkle\\ExampleSprinkle\\Authenticator\\Primary\\LDAPAuthenticator",
                    "pretty_name": "GenericCorp Domain Login",
                    "description": "Login using a Generic Corperation Domain account",
                    "allow_new_users": true,
                    "allow_association": true,
                    "options" : {
                        "account_suffix" : "@example.com",
                        "domain_controllers" : [
                            "dc1.example.com",
                            "dc2.example.com"
                        ],
                        "admin_username" : "",
                        "admin_password" : ""
                    }
                }
            },
            "external" : {
                "github" : {
                    "class_name" : "UserFrosting\\Sprinkle\\ExampleSprinkle\\Authenticator\\External\\GithubAuthenticator",
                    "pretty_name": "GitHub",
                    "description": "Login using GitHub",
                    "options" : {
                        "app_id" : "A App ID",
                        "app_secret" : "Some secret....."
                    }
                }
            },
            "secondary" : {
                "google_time_code" : {
                    "class_name" : "UserFrosting\\Sprinkle\\ExampleSprinkle\\Authenticator\\Secondary\\GoogleTimeCodeAuthenticator",
                    "pretty_name": "Google Authenticator",
                    "description": "Time based code",
                    "options" : {
                        "salt" : "AKHD3425..."
                    }
                }
            }
        }
    },
    "secondary_authentication" : {
        "enabled": true,
        "__comment": "Enables/disables 2FA... would be worth creating some slim middleware to block all 2FA routes when disabled",
        "setup_on_login": true,
        "__comment": "Whether to show the 2FA setup form on login",
        "force": true,
        "__comment": "Whether a user must have 2FA to login (will do the same as the above option, but will not have a skip button"
    }

    
}
```

## Database Tables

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
| options         | string    | JSON object of any user-specific options required |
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
| default           | boolean   | Is it the default authenticator (for Secondary Only) |
| options           | string    | JSON object of any user-specific options required |

Technically, the password field that is currently in the users table should be moved to the options page, but this may cause backwards compatibility issues, and all of the password management stuff would have to change. Probably worth only moving this for UF v5, if at all.

### remembered_devices *

Stores the remembered devices for two factor authentication - will need to be linked some how to the current remember me function. This is something that will get implemented in the second version.

| Field Name | Data Type | Description |
|:----------:|:---------:|:-----------:|
| device_id  | int       |             |
| account_id | int       |             |
| device_secret | string | A token to help identify it |
| last_login | timestamp | the last time this device was used to access this account |

## Bakery

### `authenticator:write`

Will take `identity_provider` configuration values and write them into the corresponding identity provider table. (`primary_idps`, `external_idps`, etc...) 

# Sprinkles

The account sprinkle will contain a primary IdP that handles UF logins from the database like it is now.

A new UF community sprinkle called "authentication" will be created, which will contain some additional external and secondary IdPs.
