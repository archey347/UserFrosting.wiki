### `authGuard`

This will allow for routes to be protected against users who are not logged in. If they are not logged in, then they will be redirected to the login page. If only have been partly authenticated (i.e. they also need to secoondary authentication) then they will be redirected to the secondary authenticated page.

### `partialAuthGuard`

This will protect pages against users who are not fully authenticated. This will be used with any 2FA pages which the user may interact with before completing the 2FA process.

This will also prevent users who are fully authenticated for accessing these pages.