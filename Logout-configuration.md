You need to define a logout endpoint using the `LogoutHandler` to handle logout.

**>> Read the [documentation](https://www.pac4j.org/docs/logout-endpoint.html) to understand its behavior and the available options.**

Example:

```java
path.addExactPath("/logout", new LogoutHandler(config, "/?defaulturlafterlogout"));
```

The default internal components of the `LogoutHandler` are: `UndertowSessionStore`, `UndertowHttpActionAdapter.INSTANCE`, `DefaultLogoutLogic.INSTANCE` and `UndertowContextFactory.INSTANCE`.
