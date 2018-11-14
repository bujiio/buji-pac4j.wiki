### 1) Using the `SecurityUtils.getSubject()`

Like for any Shiro web application, you can get the authenticated user via the `SecurityUtils.getSubject().getPrincipals()`.
If the user is authenticated or remembered, the appropriate principal: `Pac4jPrincipal` will be stored in the principals,
on which you can get the main profile (`getProfile` method) or all profiles (`getProfiles` method) of the authenticated user:

```java
final PrincipalCollection principals = SecurityUtils.getSubject().getPrincipals();
if (principals != null) {
    final Pac4jPrincipal principal = principals.oneByType(Pac4jPrincipal.class);
    if (principal != null) {
        CommonProfile profile = principal.getProfile();
    }
}
```

The retrieved profile is at least a `CommonProfile`, from which you can retrieve the most common attributes that all profiles share. But you can also cast the user profile to the appropriate profile according to the provider used for authentication. For example, after a Facebook authentication:

```java
FacebookProfile facebookProfile = (FacebookProfile) commonProfile;
```

### 2) Using the `ShiroProfileManager`

You can also use the pac4j components: `ShiroProfileManager` and `J2EContext` to get the profile(s) of the authenticated user.

```java
WebContext context = new J2EContext(request, response);
ProfileManager manager = new ProfileManager(context);
List<CommonProfile> profiles = manager.getAll(true);
```

Using the `true` value means that the profiles will be retrieved from the web session (web applications) while `false` means that the profiles will be retrieved from the current HTTP request (web services).
