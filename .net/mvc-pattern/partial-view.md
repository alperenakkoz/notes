# Partial View

It's very useful for breaking up a big view or reusability.

### Partial view discovery <a href="#partial-view-discovery" id="partial-view-discovery"></a>

1. `/Areas/<Area-Name>/Views/<Controller-Name>`
2. `/Areas/<Area-Name>/Views/Shared`
3. `/Views/Shared`
4. `/Pages/Shared`

Partial views can be _chained_—a partial view can call another partial view if a circular reference isn't formed by the calls.

```cshtml
@await Html.PartialAsync("_PartialName", customViewData)
@await Html.PartialAsync("_PartialName", model)
```

[https://learn.microsoft.com/en-us/aspnet/core/mvc/views/partial?view=aspnetcore-9.0](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/partial?view=aspnetcore-9.0)
