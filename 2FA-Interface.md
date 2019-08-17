
### Secondary IdP Interface
+ `$allowMultiple` - Whether to allow multiple instances of this IdP on one account
+ `function attempt($user, $formData)` - attempt a 2FA authentication request
+ `function pageForm($request, $response)` - Load secondary authentication page
+ `function getApi()` - get an API object for the external authenticator to interact with the external API directly (will return null if none available)
+ `getSetupUrl()` - the url to start setting up this particular idp for a user

#### Config Options