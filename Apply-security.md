You can protect (authentication + authorization) the URLs of web application/services by using the `SecurityHandler`.

**>> Read the [documentation](https://www.pac4j.org/docs/security-filter.html) to understand its behavior and the available options.**

Example:

```java
PathHandler path = new PathHandler();
path.addExactPath("/facebook/index.html", SecurityHandler.build(DemoHandlers.protectedIndex, config, "FacebookClient"));
```

The `SecurityHandler.build` methods accept the handler to protect, the `config`, the `clients`, `authorizers` and `matchers` and optionally a specific `SecurityLogic`. The returned handler runs in blocking mode and parses the URL-encoded form parameters.

Web applications (indirect clients) require a web session: your handlers must be wrapped by the Undertow `SessionAttachmentHandler`:

```java
Undertow server = Undertow.builder().addHttpListener(8080, "localhost")
    .setHandler(new SessionAttachmentHandler(path, new InMemorySessionManager("SessionManager"), new SessionCookieConfig()))
    .build();
```

Unless they are already defined in the `config`, the internal components are: `UndertowContextFactory.INSTANCE`, `UndertowSessionStoreFactory.INSTANCE` (the `UndertowSessionStore`), `UndertowHttpActionAdapter.INSTANCE`, `DefaultSecurityLogic.INSTANCE` and the `UndertowProfileManager` as profile manager.
