You need to define a callback endpoint using the `CallbackHandler` only for web applications (that is for `IndirectClient`). The callback endpoint must not be protected.

**>> Read the [documentation](http://www.pac4j.org/docs/callback-endpoint.html) to understand its behavior and the available options.**

Example:

```java
path.addExactPath("/callback", CallbackHandler.build(config, null, true));
```

The default internal components of the `CallbackHandler` are: `UndertowSessionStore`, `UndertowHttpActionAdapter.INSTANCE`, `DefaultCallbackLogic.INSTANCE` and `UndertowContextFactory.INSTANCE`.
