## Setting Up 2FA (from the User's Perspective)

Each secondary authentication method will be responsible for providing a page (or pages) to setup the secondary authentication method. This will be done through special controllers and routes specific for each authentication method.

The only standardized part is that there must be a single route which the user can be redirected to in order to start the setup process. For example, for one time passwords, the route a user would go to to setup 2FA for this method would be `/account/authentication/secondary/otp/setup`. Then any other required setup pages would be inside this directory.