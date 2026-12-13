# Razor Syntax for Views

In Razor (`.cshtml`) files, the `@` symbol transitions from HTML into C#.

- `@expression` — Single inline C# expression.
- `@{ ... }` — Multi-line C# code block.

```cshtml
@{
    var greeting = "Hello, Razor!";
}

<p>@greeting</p>
```

## Source

- [Razor syntax reference for ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/razor?view=aspnetcore-9.0)
