# Tag helpers

Tag Helpers enable server-side code to participate in creating and rendering HTML elements in Razor files.

[https://learn.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/intro?view=aspnetcore-9.0](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/intro?view=aspnetcore-9.0)

For example the first one is cshtml, second one is HTML

```cshtml
<label asp-for="Movie.Title"></label>
```

```html
<label for="Movie_Title">Title</label>
```

asp-controller , asp-action. With these you specify controller and it action what will happen if you used it depends on these.<br>
