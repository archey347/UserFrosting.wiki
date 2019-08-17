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
