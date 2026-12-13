# Return Types in Controller Actions

- **`IActionResult`** — Flexible return type when an action can return multiple result types, such as a view, a redirect, JSON, or HTTP status codes (`NotFound()`, `BadRequest()`, `Ok()`, etc.).
- **`ActionResult<T>`** — Combines a specific return type `T` with `IActionResult` status codes (commonly used in Web APIs).
- **Specific type** — Returns a concrete type directly (e.g., `string`, `int`, or a model object).

## Sources

- [Controller action return types in ASP.NET Core Web API (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/web-api/action-return-types?view=aspnetcore-9.0#actionresult-vs-iactionresult)
- [Various Return Types from MVC Controller (C# Corner)](https://www.c-sharpcorner.com/UploadFile/dacca2/various-return-types-from-mvc-controller/)
