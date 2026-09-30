You need to define a callback endpoint using the `CallbackHandler` only for web applications (that is for `IndirectClient`). The callback endpoint must not be protected.

**>> Read the [documentation](https://www.pac4j.org/docs/callback-endpoint.html) to understand its behavior and the available options.**

Example:

```java
path.addExactPath("/callback", CallbackHandler.build(config));
```

The `CallbackHandler.build` methods accept the `config`, the `defaultUrl`, the `renewSession` and `defaultClient` options and a specific `CallbackLogic`:

```java
path.addExactPath("/callback", CallbackHandler.build(config, "/home", true, "FacebookClient", null));
```

When the callback URL does not identify the client, the `defaultClient` is used or, if there is only one indirect client, this one.

Unless they are already defined in the `config`, the internal components are: `UndertowContextFactory.INSTANCE`, `UndertowSessionStoreFactory.INSTANCE` (the `UndertowSessionStore`), `UndertowHttpActionAdapter.INSTANCE`, `DefaultCallbackLogic.INSTANCE` and the `UndertowProfileManager` as profile manager.
