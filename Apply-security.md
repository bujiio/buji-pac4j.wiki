You can protect (authentication + authorization) the URLs of web application/services by using the `SecurityFilter`.

**>> Read the [documentation](http://www.pac4j.org/docs/security-filter.html) to understand its behavior and the available options.**

It must be defined in your `shiro.ini` file:

```properties
[main]
facebookSecurityFilter = io.buji.pac4j.filter.SecurityFilter
facebookSecurityFilter.config = $config
facebookSecurityFilter.clients = FacebookClient

[url]
/facebook/** = facebookSecurityFilter
```

The default internal components of the `SecurityFilter` are: `ShiroSessionStore.INSTANCE`, `JEEHttpActionAdapter.INSTANCE`, `DefaultSecurityLogic.INSTANCE` and `JEEContextFactory.INSTANCE`.
