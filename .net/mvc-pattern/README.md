# MVC Pattern

MVC stands for Model, View, Controller.\
\
Controller handles HTML requests. Based on these requests it will use models to retrieve data from the database. After that it will call the necessary view.

[How to create Controller](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-controller?view=aspnetcore-9.0&tabs=visual-studio)

Views are the pages you see in the browser. It's `cshtml` type. It's a combination of C# and HTML. It good's to know that you don't need copy paste HTML. For the page you use the layout. It's inside a folder that has same name as the controller and view's name come from the action name (controller function).

[How to add view](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-view?view=aspnetcore-9.0&tabs=visual-studio)

```csharp
return View()
return View("name")
```

Lastly there is the model. Models are the representation of a table.&#x20;

[How to add Model](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-model?view=aspnetcore-9.0&tabs=visual-studio)

