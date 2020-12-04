### 1) Using the regular Shiro logout

Like for any Shiro webapp, use the default logout filter (in your `shiro.ini` file):

```properties
[url]
/logout = logout
```

### 2) Using the pac4j logout

You may also the *pac4j* `LogoutFilter` to handle logout.

**>> Read the [documentation](http://www.pac4j.org/docs/logout-endpoint.html) to understand its behavior and the available options.**

You can define it in the `shiro.ini` file:

```properties
[main]
pac4jLogout = io.buji.pac4j.filter.LogoutFilter
pac4jLogout.config = $config

pac4jCentralLogout = io.buji.pac4j.filter.LogoutFilter
pac4jCentralLogout.config = $config
pac4jCentralLogout.localLogout = false
pac4jCentralLogout.centralLogout = true
pac4jCentralLogout.logoutUrlPattern = http://localhost:8080/.*

[urls]
/pac4jLogout = pac4jLogout
/pac4jCentralLogout = pac4jCentralLogout
```

The default internal components of the `LogoutFilter` are: `ShiroSessionStore.INSTANCE`, `JEEHttpActionAdapter.INSTANCE`, `DefaultLogoutLogic.INSTANCE` and `JEEContextFactory.INSTANCE`.
