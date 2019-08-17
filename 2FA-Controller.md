## `SecondaryAuthController` 
 **Handles any 2 factor authentication routes/pages**
  + `/account/auth/secondary` - select a 2FA method
  + `/account/auth/secondary/setup` - page where they can select a 2FA method to setup
  + `/account/auth/secondary/{auth_slug}` - form for specific 2FA method
  + `/account/auth/secondary/{auth_slug}/authenticate` - process a form request for 2FA