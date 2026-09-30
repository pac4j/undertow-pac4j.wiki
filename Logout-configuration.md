You need to define a logout endpoint using the `LogoutHandler` to handle logout.

**>> Read the [documentation](https://www.pac4j.org/docs/logout-endpoint.html) to understand its behavior and the available options.**

Example:

```java
path.addExactPath("/logout", new LogoutHandler(config, "/?defaulturlafterlogout"));
```

The `LogoutHandler` constructors accept the `config`, the `defaultUrl` and the `logoutUrlPattern`. The `localLogout`, `destroySession`, `centralLogout` options and a specific `LogoutLogic` can be defined via setters.

Unless they are already defined in the `config`, the internal components are: `UndertowContextFactory.INSTANCE`, `UndertowSessionStoreFactory.INSTANCE` (the `UndertowSessionStore`), `UndertowHttpActionAdapter.INSTANCE`, `DefaultLogoutLogic.INSTANCE` and the `UndertowProfileManager` as profile manager.
