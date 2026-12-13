# MVC Pattern

**MVC** stands for **Model–View–Controller**, a design pattern that separates an application into three main components.

## Controller

A **Controller** handles incoming HTTP requests, uses models to retrieve or update data in the database, and returns the appropriate view or response.

```csharp
return View();
return View("ViewName");
```

- [Add a controller to an ASP.NET Core MVC app (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-controller?view=aspnetcore-9.0&tabs=visual-studio)

## View

**Views** are the UI pages rendered in the browser. They use `.cshtml` files (a combination of C# Razor syntax and HTML). Shared page markup is placed in a [Layout](layout-for-views.md) so you do not have to copy-paste HTML across pages.

By convention, a view lives in a folder named after its controller (`Views/<ControllerName>/`) and is named after the controller action (`<ActionName>.cshtml`).

- [Add a view to an ASP.NET Core MVC app (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-view?view=aspnetcore-9.0&tabs=visual-studio)

## Model

**Models** represent the application's data and business logic—often mapping directly to tables in a database.

- [Add a model to an ASP.NET Core MVC app (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-model?view=aspnetcore-9.0&tabs=visual-studio)
