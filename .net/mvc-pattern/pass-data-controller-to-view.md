# Pass Data from Controller to View

1. **ViewModel** *(recommended)* — Strongly typed class tailored to a view, giving compile-time type safety and IntelliSense.
   - [ViewModel in ASP.NET Core MVC (Dot Net Tutorials)](https://dotnettutorials.net/lesson/view-model-asp-net-core-mvc/)
2. **ViewData** — Dictionary (`ViewDataDictionary`) with `string` keys and `object` values. Requires type casting for non-string values and lasts for a single HTTP request.
   - [ViewData in ASP.NET Core MVC (Dot Net Tutorials)](https://dotnettutorials.net/lesson/viewdata-asp-net-core-mvc/)
3. **ViewBag** — Dynamic wrapper around `ViewData`. Avoids explicit casting, but has no compile-time type checking and lasts for a single HTTP request.
   - [ViewBag in ASP.NET Core MVC (Dot Net Tutorials)](https://dotnettutorials.net/lesson/viewbag-asp-net-core-mvc/)
4. **TempData** — Persists data across a redirect (from one HTTP request to the next), unlike `ViewData` and `ViewBag`.
   - [TempData in ASP.NET Core MVC (Dot Net Tutorials)](https://dotnettutorials.net/lesson/tempdata-in-asp-net-core-mvc/)
