You need to add the required dependencies:
 
- the `undertow-pac4j` library (<em>groupId</em>: **org.pac4j**, *version*: **6.1.0**)
- the `undertow-core` library (<em>groupId</em>: **io.undertow**, *version*: from **2.0.x** to **2.4.x**): it's a `provided` dependency of `undertow-pac4j`, so you must add it explicitly
- the appropriate `pac4j` [submodules](https://www.pac4j.org/docs/clients.html) (<em>groupId</em>: **org.pac4j**, *version*: **6.5.9**): `pac4j-oauth` for OAuth support (Facebook, Twitter...), `pac4j-cas` for CAS support, `pac4j-ldap` for LDAP authentication, etc.

All released artifacts are available in the [Maven central repository](https://central.sonatype.com/search?q=g%3Aorg.pac4j).
