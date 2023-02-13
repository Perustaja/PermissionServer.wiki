# Quickstart
The following things are required for PermissionServer to work:
* Permission & permission category enums.
* An authorization evaluator which actually makes your decisions.
* Some statements in ```Program.cs``` or wherever you configure your application and it's service container.

## Installation
If using multi-tenancy:

```dotnet add package PermissionServer```

Or:

```dotnet add package PermissionServer.Singletenant```

## Enums
Define your permission and permission category enums. These have optional attributes which contain data about your attribute. These should be created in a way that allows both your client and your authority to use them, for instance in a shared library.
```
public enum MyPermission : byte
{
    [PermissionData<MyPermissionCategory>(MyPermissionCategory.Aircraft, "Create Aircraft", "Users with this permission can create aircraft.")]
    AircraftCreate
}
```
The ```PermissionData``` attribute contains a category to link the permission to, a name, and a description.

```
public enum MyPermissionCategory : byte
{
    [CategoryData("Aircraft")]
    Aircraft
}
```
The ```CategoryData``` attribute contains a name for the category, if one isn't provided the name of the value is used (in this case there'd be no difference without the attribute). The PermissionData attribute can have the generic [removed](https://github.com/Perustaja/PermissionServer/wiki/Optional-Configuration#non-generic-authorize-attributes) if desired.

## Evaluator 
You must provide an evaluator that takes the data used to actually make the decision. All you have to do is implement the ```IAuthorizationEvaluator``` interface provided by the package. If you're using the single-tenant package, the tenant id parameter will be absent. This only needs to be present in the authority application.
```
public class MyEvaluator : IAuthorizationEvaluator
{
    public async Task<AuthorizeDecision> EvaluateAsync(string userId, string tenantId, params string[] perms) 
    { 
        // determine if the user has the permissions and access to the tenant. For instance, if no permissions are supplied 
        // check if the user has access to the tenant
    }
}
```

## Minimal application configuration
The application must be configured before and after the ```WebApplicationBuilder``` is built. Your authority will have the evaluator registered, and client will not need this. The only requirement is the url of the opposing server.

In the authority:
```Program.cs```
```
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddPermissionServer<MyPermission, MyPermissionCategory>()
    .AddRemoteAuthorization<MyEvaluator>("https://uri-to-your-client");

var app = builder.ConfigureServices();
app.UsePermissionServer();
```

In your client:
```Program.cs```
```
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddPermissionServer<MyPermission, MyPermissionCategory>()
    .AddRemoteAuthorization("https://uri-to-your-authority");

var app = builder.ConfigureServices();
app.UsePermissionServer();
```

## User and tenant id sourcing
By default, the user id is sourced through your JWT's "sub" claim. Your tenant id is sourced through your route data template as defined in your controller. [Read more here.](https://github.com/Perustaja/PermissionServer/wiki/Optional-Configuration#custom-route-data-identifiers)

For further configuration options, see [optional configuration](#placeholder). Some common ones include [Entity Framework support](#non-generic-authorize-attributes) and [multiple clients or servers](#non-generic-authorize-attributes).