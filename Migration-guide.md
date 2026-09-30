### 6.0 -> 6.1

The `CallbackHandler` no longer uses the first client as the default client. If the callback URL does not identify the client and you have several indirect clients, define the `defaultClient` via the `CallbackHandler.build(config, defaultUrl, renewSession, defaultClient, callbackLogic)` method.

The `SecurityHandler` no longer forces the `UndertowProfileManager`: it's only the default profile manager. If you define your own `ProfileManagerFactory`, the Undertow security context is populated only if your profile manager extends the `UndertowProfileManager`.

The session renewal changes the session identifier of the existing session (the Undertow session listeners receive a `sessionIdChanged` event) instead of creating a new session. The `sessionCookieName` property of the `UndertowSessionStore` is deprecated and no longer used.

Like the `CallbackHandler`, the `SecurityHandler` parses the URL-encoded form parameters: they are available in the `FormDataParser.FORM_DATA` exchange attachment, not in the raw request body.

### -> 6.x

Version 6.x of pac4j is now required. JDK 17 is required too.

### -> 5.x

Version 5.x of pac4j is now required. JDK 11 is required too.

The `multiProfile` and `saveInSession` options are now removed from the filters and handled at the `Client` level.

### 3.0 -> 4.0

Version 4.x of pac4j is now required.

The `UndertowNopHttpActionAdapter` component is renamed as `UndertowHttpActionAdapter` and performs a real HTTP adaptation.

### 2.0 -> 3.0

Version 3.x of pac4j is now required.

### 1.2 -> 2.0

Version 2.x of pac4j is now required.

`ApplicationLogoutHandler` is renamed `LogoutHandler` and gained getters and setters for the new settings `localLogout` (remove pac4j profiles from web session), `destroySession` (destroy web session on logout) and `centralLogout` (redirect user to identity provider for central logout).

### 1.1 -> 1.2

The `SecurityMechanism` is replaced by a `SecurityHandler` (more in the spirit of the pac4j "security filter"). It populates the Undertow security context with the authenticated user as a `Pac4jaccount`

The `ApplicationLogoutHandler` behaviour has slightly changed: even without any url request parameter, the user will be redirected to the `defaultUrl` if it has been defined.

### 1.0 -> 1.1

The `ClientAuthenticationMechanism` has been replaced by the `SecurityMechanism` and now handle both authentication and authorizations.

The `HttpResponseHelper` has been renamed in `ExchangeHelper`.

The application logout process is managed with the `ApplicationLogoutHandler`.
