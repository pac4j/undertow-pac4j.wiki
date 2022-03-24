You can protect (authentication + authorization) the URLs of web application/services by using the `SecurityHandler`.

**>> Read the [documentation](https://www.pac4j.org/docs/security-filter.html) to understand its behavior and the available options.**

Example:

```java
PathHandler path = new PathHandler();
path.addExactPath("/facebook/index.html", SecurityHandler.build(DemoHandlers.protectedIndex, config, "FacebookClient"));
```

The default internal components of the `SecurityHandler` are: `UndertowSessionStore`, `UndertowHttpActionAdapter.INSTANCE`, `DefaultSecurityLogic.INSTANCE` and `UndertowContextFactory.INSTANCE`.
