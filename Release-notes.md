See the [pac4j release notes](http://www.pac4j.org/docs/release-notes.html) as well.

**Version 6.1.1**:
- Upgrade to pac4j v6.6
- [SECURITY] Security fix

**Version 6.1.0**:
- Upgrade to pac4j v6.5
- Support of Undertow v2.4
- Fix the session cookies with Undertow v2.4 (`NumberFormatException`)
- [SECURITY] Fix the session renewal when the session cookie is not named `JSESSIONID`: the session identifier was not changed
- Fix the back-channel logout (`ClassCastException` on the trackable session)
- The prefix of the `UndertowSessionStore` is applied to the session attributes
- The specific logics given to the `SecurityHandler`, `CallbackHandler` and `LogoutHandler` are used
- The `CallbackHandler` no longer uses the first client as default client and has a new `build` method to define the `renewSession` and `defaultClient` options
- The `UndertowProfileManager` is a default setting and no longer overrides a profile manager factory defined in the `config`
- The `Pac4jAccount` is serializable
- The `SecurityHandler` parses the URL-encoded form parameters
- The `LogoutHandler` runs in blocking mode outside the IO thread
- Explicit error when no `SessionAttachmentHandler` is defined and a web session is required
- The query string parameters come before the form parameters and their values are merged
- Fix duplicated `Content-Type` headers

**Version 6.0.1**:
- Set SameSite policy for Cookie

**Version 6.0.0**:
- Upgrade to pac4j v6

**Version 5.0.1**:
- Fix a bug on the form data retrieval (`UndertowWebContext`)

**Version 5.0.0**:
- Update to pac4j v5.4

**Version 4.1.1**:
- [SECURITY] Fix the session renewal
- Update to pac4j v4.4

**Version 4.1.0**:
- Using Undertow attachments for request attributes instead of serializing them in path parameters
- Upgrade to pac4j v4.3
- Update to Undertow v2.2

**Version 4.0.0**:
- Upgrade to pac4j v4
- Update to Undertow v2.1

**Version 3.0.0**:
- Upgrade to pac4j v3.4
- Update to Undertow v2

**Version 2.0.0**:
- Upgrade to pac4j v2.2.1
- The `LogoutHandler` handles both the local and central logout

**Version 1.2.3**:
- Fix issue on the `getScheme` method

**Version 1.2.2**:
- Upgrade to pac4j v1.9.4 (security fix)

**Version 1.2.1**:
- Upgrade to pac4j v1.9.2 (improved CAS, JWT and OpenID Connect supports)
- Add the `UndertowProfileManager`

**Version 1.2.0:**
- Upgrade to pac4j v1.9.1 and Java 8
- Multi-profiles support
- `SecurityMechanism` becomes `SecurityHandler`
- Updated algorithm for the application logout

**Version 1.1.0**:
- Based on pac4j v1.8: REST support (basic auth, header, request parameter, IP), new authentication mechanisms (LDAP, JWT, SQL, MongoDB, Stormpath), authorizations
- Application logout support
- A specific client can be dynamically selected for authentication

**Version 1.0.0**:
- Based on pac4j v1.7: supports for CAS / OAuth / OpenID / SAML / HTTP / GAE / OpenID Connect