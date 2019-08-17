
### Session variables
* `account.current_user_id` - the user id of a part of fully authenticated user
* `account.fully_authenticated` - has the user been **fully** authenticated 

The session keys will be configurable in the config like before

### Authorization checks

To prevent authorizer checks from passing when the user is only partially logged in, the `currentUser` service must only return a user when they are fully authenticated.

However, the secondary controllers and IdPs require some method of knowing what user is trying to log in. There will be a new `partialUser` service which returns a user only if they are partially authenticated, and have `currentUser` PHP only return a user when they are fully authenticated. That way, if the `checkAccess` function is used, it will fail if the user is not fully logged in.

You could argue that this shouldn't matter as the `authGuard` middleware should protect against people who are not fully logged in, but a programmer may forget to add the middleware to the route, so it would be useful to have this secondary catch.

When 2FA is completed, the controller should all the `redirect.onLogin` service to redirect the user to the appropriate place.