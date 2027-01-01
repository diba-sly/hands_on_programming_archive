# ASP.NET Core request pipeline

ASP.NET Core middleware components form an ordered HTTP request pipeline. Each component can run code before and after the next component, or short-circuit the pipeline. Ordering matters: for example, authentication should run before authorization.

## Hosting and middleware

When hosted behind IIS, IIS and the ASP.NET Core Module provide hosting integration and may handle responsibilities such as process management and TLS termination, depending on the hosting configuration. IIS is not an ASP.NET Core middleware component.

Application middleware commonly handles:

- Exception handling and request logging
- HTTPS redirection and static files
- Authentication and authorization
- Request/response transformations
- Routing and endpoint execution

## Routing and endpoints

Routing is commonly split into two stages:

1. `UseRouting` matches the request path and HTTP method to an endpoint and makes route values available.
2. Endpoint execution invokes the selected endpoint, such as an MVC controller action, a Razor Page, or a minimal API handler.

With the modern hosting model, endpoint execution is commonly added through `MapControllers`, `MapRazorPages`, or `MapGet`/other `Map` methods. Middleware placement around routing and endpoint execution affects which components can inspect the selected endpoint.

```csharp
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.MapRazorPages();
```

This is a simplified example; applications may require additional middleware and different endpoint mappings.

## References

- [ASP.NET Core middleware](https://learn.microsoft.com/aspnet/core/fundamentals/middleware/)
- [Routing in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/routing)
- [Host ASP.NET Core on IIS](https://learn.microsoft.com/aspnet/core/host-and-deploy/iis/)
