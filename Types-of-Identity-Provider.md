Each identity provider will be defined as a class, extending either a primary, secondary or external identity provider abstract class.

There will then be an identity provider service which allows for an identity provider to be get() by slug, as defined in the configuration.

### Primary
Uses a standard username/password combination such as LDAP. Uses UserFrosting's default login page to input the credentials. Are processed according to set priority until one is successful. 

### External
Requires the user to be redirected to an external site for authentication, such as OAuth.

### Secondary
Any two-factor authentication methods. 