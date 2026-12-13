# Layout for Views

In an ASP.NET Core MVC app, the default layout file is located at `Views/Shared/_Layout.cshtml`.

An application can have multiple layouts, or a view can opt out of using a layout (`Layout = null;`). To specify a layout inside a view:

```cshtml
@{
    Layout = "_Layout";
}
```

Layouts use `@RenderBody()` to inject the main view content and **sections** (`@RenderSection` / `@section`) to render specific content in designated places (such as page-specific scripts).

## Source

- [Layout in ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/layout?view=aspnetcore-9.0)
