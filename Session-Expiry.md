At the moment, UF relies on the expiry of the PHP session cookies for the session to expire. These can easily be edited in the developer tools of most web browsers, meaning that sessions can be extended maliciously.

It also makes it a lot harder for UF to distinguish between a new session and one that has expired.

Instead, the expiry date should be stored in the PHP session itself, on the server, so that it can't be changed. Then, when the user makes a request, the expiry date can be checked, and then the user redirected to either a login page, or a adminlte lockscreen page.