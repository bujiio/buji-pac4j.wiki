You need to define a callback endpoint using the `CallbackFilter` only for web applications (that is for `IndirectClient`). The callback endpoint must not be protected.

**>> Read the [documentation](http://www.pac4j.org/docs/callback-endpoint.html) to understand its behavior and the available options.**

It can be defined in your `shiro.ini` file:

```properties
[main]
callbackFilter.defaultUrl = /afterCallback

[url]
/callback = callbackFilter
```

The `callbackFilter` component and its `config` are automatically defined by default (thanks to the `Pac4jIniEnvironment` component).

The default internal components of the `CallbackFilter` are: `ShiroSessionStore.INSTANCE`, `JEEHttpActionAdapter.INSTANCE`, `DefaultCallbackLogic.INSTANCE` and `JEEContextFactory.INSTANCE`.
