# Optional configuration
## EntityFramework management of permission and permission category
Use ```AddEntityFrameworkStores<TContext>``` when you register PermissionServer, and then make a call within your context's ```OnModelCreating()``` override.

```Program.cs```
```
builder.Services.AddPermissionServer<MyPermission, MyPermissionCategory>()
    .AddRemoteAuthorization<MyEvaluator>()
    .AddEntityFrameworkStores<MyDbContext>();
```

```MyDbContext.cs```
```
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.AddPermissionServer<PermissionEnum, PermissionCategoryEnum>();
}
```

Now apply migrations and generate your database normally. Note that changes to your enum values will affect the database, but only during migrations. Whenever migrations are applied, PermissionServer will synchronize these two enums to your database. It's up to you to ensure breaking changes are handled, for example cascading deletion of relational objects when a permission is deleted. 

## More than just 1 client & 1 authority
To have multiple clients, but one authority, supply all of the client urls when registering PermissionServer in your authority:
```Program.cs```
```
builder.Services.AddPermissionServer<MyPermission, MyPermissionCategory>()
    .AddRemoteAuthorization<MyEvaluator>(new [] {"client-1-url", "client-2-url" });
```

To have multiple authorities for one client, within the client supply a tuple where each contains a name for the authority to be used in attributes and its url:
```Program.cs```
```
builder.Services.AddPermissionServer<MyPermission, MyPermissionCategory>()
    .AddRemoteAuthorization(new[] 
        {("authority1", new Uri("url-to-authority1")), 
         ("authority2", new Uri("url-to-authority2"))};
    );
```

Then, in your attributes, supply the name for the authority you want to target.
```
[RemoteAuthorize<PermissionEnum>("authority1", PermissionEnum.AircraftCreate)]
```

## Non-generic authorize attributes
If the usage of generic attributes is a nuisance or ugly to you, you can inherit from the attributes provided and not need to supply your enum type each call like so:
```
public class LocalAuthorizeAttribute : LocalAuthorizeAttribute<PermissionEnum>
{
    public LocalAuthorizeAttribute(params PermissionEnum[] permissions) : base(permissions) { }
}
```

You can now use this attribute without the generic parameter across your application. The same applied for ```PermissionDataAttribute``` but with different parameters, e.g.:
```
public class PermissionAttribute : PermissionDataAttribute<PermissionCategoryEnum>
{
    public PermissionAttribute(PermissionCategoryEnum cat, string name, string desc) : base(cat, name, desc) { }
}
```

### Custom route data identifiers
By default, the multi-tenant version of PermissionServer assumes your controllers have a route key with the name 'tenantId'. This is how the tenant id is obtained for each request. If you want to use this method but name your routedata key something else, this can be configured.

Similarly, by default the user id is grabbed from the 'sub' claim of your JWT. If you need it from, say, a 'userId' claim or something else, this can also be configured.

The following solves both issues
```Program.cs```
```
builder.Services.AddPermissionServer<PermissionEnum, PermissionCategoryEnum>(o =>
    {
        o.RouteDataTenantIdentifier = "myOtherIdentifier";
        o.JwtClaimUserIdentifier = "userId"
    });
```

The above routedata identifier would work with an attribute of e.g. ```[HttpGet(myendpoint/{myOtherIdentifier}/resource)]```.

## Custom user id and tenant id providers
If your tenant id and user id are obtained in other means, you can implement the interfaces and register them yourself, like so:
```Program.cs```
```
builder.Services.AddPermissionServer<PermissionEnum, PermissionCategoryEnum>()
    .AddTenantProvider<MyTenantProvider>()
    .AddUserProvider<MyUserProvider>();
```
the ```ITenantProvider``` and ```IUserProvider``` interfaces are provided in either packages.