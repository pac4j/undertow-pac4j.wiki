You can log out the current authenticated user using the `LogoutHandler`. It has the following behaviour:

1) after logout, the user is redirected to the url defined by the `url` request parameter if it matches the `logoutUrlPattern`

2) or the user is redirected to the `defaultUrl` if it is defined

3) otherwise, a blank page is displayed.


The following parameters are available:

1) `defaultUrl` (optional): the default logout url if no `url` request parameter is provided or if the `url` does not match the `logoutUrlPattern` (not defined by default)

2) `logoutUrlPattern` (optional): the logout url pattern that the `url` parameter must match (only relative urls are allowed by default).

3) `localLogout` (optional): remove pac4j profiles from web session (default: true)

4) `destroySession` (optional): destroy web session on logout / tell browser to delete session cookie (default: false)

5) `centralLogout` (optional): redirect user to identity provider for central logout (default: false)

Example:

```java
path.addExactPath("/logout", new LogoutHandler(config, "/?defaulturlafterlogout"));
```
