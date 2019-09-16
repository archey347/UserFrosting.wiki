# Sessions Table

At the moment, the `UserFrosting\Session` library handles fetching the session on each request. This table will run alongside the current session system, with the session_id matching the id of the actual PHP session ID. The PHP id will be regenerated each time the user is logged in, so this will be represented as a new session in this table.

In the configuration, there will be the option to enable or disable simultaneous login. It would also probably be useful to have a page/widget that allows you to manage any active sessions. 

| Column Name | Type | Description |
|-------------|------|-------------|
| id          | int  | Index .. don't know if it's possible to get duplicate php session IDs |
| session_id          | int  | from `session->getId()` |
| user_id     | int  | User ID     |
| client_ip   | string | |
| expires     | timestamp | The date the session      |
| browser     | string | from (`get_browser()`)[https://www.php.net/manual/en/function.get-browser.php] |
| os          | string | from (`get_browser()`)[https://www.php.net/manual/en/function.get-browser.php] |

It also might be worth changing the activities table so that it associates with a session rather than a user