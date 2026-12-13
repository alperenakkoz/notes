# Tag Helpers

**Tag Helpers** enable server-side C# code to participate in creating and rendering HTML elements in Razor (`.cshtml`) files.

For example, this Razor markup:

```cshtml
<label asp-for="Movie.Title"></label>
```

renders as the following HTML:

```html
<label for="Movie_Title">Title</label>
```

Attributes such as `asp-controller` and `asp-action` target a specific controller and action method (for example, on `<a>` or `<form>` elements) to generate the corresponding URL.

## Source

- [Tag Helpers in ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/intro?view=aspnetcore-9.0)
