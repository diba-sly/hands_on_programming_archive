# ASP.NET Core MVC filters

MVC filters run at specific points in the MVC action-invocation pipeline. They are different from middleware, which participates in the broader HTTP request pipeline.

## Filter types

| Type | Interface | Typical use |
| --- | --- | --- |
| Authorization | `IAuthorizationFilter` / `IAsyncAuthorizationFilter` | Authorization within the MVC filter pipeline. Prefer ASP.NET Core authorization policies for most authorization requirements. |
| Resource | `IResourceFilter` / `IAsyncResourceFilter` | Work before and after the rest of the filter pipeline, such as short-circuiting or resource caching. |
| Action | `IActionFilter` / `IAsyncActionFilter` | Logic immediately before and after an action method. |
| Result | `IResultFilter` / `IAsyncResultFilter` | Logic around result execution, such as changing response headers. |
| Exception | `IExceptionFilter` / `IAsyncExceptionFilter` | Handling exceptions raised during MVC action execution. It does not handle every exception in the application; middleware is often a better choice for global handling. |

## Registering a filter

An attribute can be applied to a controller or action when the filter is suitable for attribute use. For dependency-injected filters, use `ServiceFilter` or `TypeFilter`:

```csharp
[ServiceFilter(typeof(CustomActionFilter))]
public class OrdersController : Controller
{
}
```

Register the filter type in dependency injection:

```csharp
builder.Services.AddScoped<CustomActionFilter>();
```

Filters can also be registered globally through MVC options:

```csharp
builder.Services.AddControllersWithViews(options =>
{
    options.Filters.AddService<CustomResourceFilter>();
});
```

Registering a filter globally does not make it the first component in the HTTP pipeline; middleware and MVC pipeline ordering are separate concerns.

## References

- [Action Filters in ASP.NET Core](https://www.c-sharpcorner.com/article/action-filters-in-asp-net-core/)
- [TypeFilter and ServiceFilter in ASP.NET Core MVC](https://dotnettutorials.net/lesson/difference-between-typefilter-and-servicefilter-in-asp-net-core-mvc/)
- [Filters in ASP.NET Core](https://learn.microsoft.com/aspnet/core/mvc/controllers/filters)
