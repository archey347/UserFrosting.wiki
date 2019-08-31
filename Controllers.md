## AccountController
Handles CRUD for normal UF users.


## AuthenticationController
Handles the login page, and login submit. This will also include the forgot your password/resend account verification email. If this gets implemented in UF v4, there will be redirects to support the legacy routes. (Also by using routes for the new system I can still use the old auth system side by side for a while for testing)

### Methods

### Routes
  + `/account/auth/primary` - sign in page
  + `/account/auth/primary/login` - handle login page
  + `/account/auth/primary/forgot-password` - forgot password page (POST - handle form)
  + `/account/resend-verification` - resend verification email

## ExternalAuthController

Handles redirects to and callbacks from external sources.

### Methods

### Routes
  + `/account/auth/external/{auth_slug}/redirect` - redirect a user to the external source
  + `/account/auth/external/{auth_slug}/callback` - the callback url from the external authentication site
