# Partial View

A **Partial View** is a reusable Razor markup file (`.cshtml`) that renders inside another view. It is useful for breaking up large views and avoiding duplicated UI markup.

## Partial View Discovery

When referenced by name without a file extension, ASP.NET Core searches for partial views in the following order:

1. `/Areas/<Area-Name>/Views/<Controller-Name>`
2. `/Areas/<Area-Name>/Views/Shared`
3. `/Views/Shared`
4. `/Pages/Shared`

Partial views can be **chained**—one partial view can render another partial view as long as no circular reference is created.

## Rendering a Partial View

```cshtml
@await Html.PartialAsync("_PartialName", customViewData)
@await Html.PartialAsync("_PartialName", model)
```

## Source

- [Partial views in ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/partial?view=aspnetcore-9.0)
