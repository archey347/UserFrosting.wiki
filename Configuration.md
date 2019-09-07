## Configuration

Each identity provider may be added to configuration files under the `identity_providers` key.
For each provider, the following keys are required:

| Key | Options | Description |
|:----------:|:---------:|:-----------|
| `priority` | integer                   | Sets the order in which identity providers are processed. The highest priority is `1`. Additional identity providers should ascend sequentially.|
| `type`     | `primary` or `external`   | Determines the interface used for the identity provider.  |
| `enabled`  | boolean | Sets whether or not this identity provider is enabled |

```JSON
{
   "identity_providers":{
      "slug": {
         "priority":1,
         "type":"primary",
         "class_name":"UserFrosting\\Sprinkle\\ExampleSprinkle\\IdentityProvider\\PluginType\\AuthenticatorClassName",
         "pretty_name":"Human readable name here",
         "description":"Description to put under the pretty name",
         "options":{
            "option1":"Additional Settings Go Here"
         }
      }
   }
}
```

#### Example

```JSON
{
    "identity_providers": {
        "database": {
            "priority": 1,
            "type": "primary",
            "class_name": "DatabaseAuthenticator"
        },
        "ldap": {
            "priority": 2,
            "type": "primary",
            "enabled": true,
            "class_name": "UserFrosting\\Sprinkle\\ExampleSprinkle\\Authenticator\\Primary\\LDAPAuthenticator",
            "pretty_name": "GenericCorp Domain Login",
            "description": "Login using a Generic Corperation Domain account",
            "allow_new_users": true,
            "allow_association": true,
            "options": {
                "account_suffix": "@example.com",
                "domain_controllers": [
                    "dc1.example.com",
                    "dc2.example.com"
                ],
                "admin_username": "",
                "admin_password": ""
            }
        },
        "github": {
            "priority": 3,
            "type": "external",
            "class_name": "UserFrosting\\Sprinkle\\ExampleSprinkle\\Authenticator\\External\\GithubAuthenticator",
            "pretty_name": "GitHub",
            "description": "Login using GitHub",
            "options": {
                "app_id": "A App ID",
                "app_secret": "Some secret....."
            }
        },
        "secondary": {
            "google_time_code": {
                "class_name": "UserFrosting\\Sprinkle\\ExampleSprinkle\\Authenticator\\Secondary\\GoogleTimeCodeAuthenticator",
                "pretty_name": "Google Authenticator",
                "description": "Time based code",
                "options": {
                    "salt": "AKHD3425..."
                }
            },
            "secondary_authentication": {
                "enabled": true,
                "_comment": "Enables/disables 2FA... would be worth creating some slim middleware to block all 2FA routes when disabled",
                "setup_on_login": true,
                "__comment": "Whether to show the 2FA setup form on login",
                "force": true,
                "___comment": "Whether a user must have 2FA to login (will do the same as the above option, but will not have a skip button"
            }
        }
    }
}
```
