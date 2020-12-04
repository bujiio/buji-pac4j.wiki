### 1) Using the `SecurityUtils.getSubject()`

Like for any Shiro web application, you can get the authenticated user via the `SecurityUtils.getSubject().getPrincipals()`.
If the user is authenticated or remembered, the appropriate principal: `Pac4jPrincipal` will be stored in the principals,
on which you can get the main profile (`getProfile` method) or all profiles (`getProfiles` method) of the authenticated user:

```java
final PrincipalCollection principals = SecurityUtils.getSubject().getPrincipals();
if (principals != null) {
    final Pac4jPrincipal principal = principals.oneByType(Pac4jPrincipal.class);
    if (principal != null) {
        UserProfile profile = principal.getProfile();
    }
}
```


### 2) Using the `ShiroProfileManager`

Alternatively, you can get the profile of the authenticated user using the `ShiroProfileManager` (which inherits from the `ProfileManager`).

**>> Read the [documentation](http://www.pac4j.org/docs/profile-manager.html) of the `ProfileManager` component**.

Example:

```java
WebContext context = new JEEContext(request, response);
ShiroProfileManager manager = new ShiroProfileManager(context);
List<UserProfile> profiles = manager.getProfiles();
```
