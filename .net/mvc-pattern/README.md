# MVC Pattern

MVC stands for Model, View, Controller.\
\
Controller handles HTML requests. Based on these requests it will use models to retrieve data from the database. After that it will call the necessary view.

{% embed url="https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-controller?view=aspnetcore-9.0&tabs=visual-studio" %}
How to create Controller
{% endembed %}

Views are the pages you see in the browser. It's `cshtml` type. It's a combination of C# and HTML. It good's to know that you don't need copy paste HTML. For the page you use the layout. It's inside a folder that has same name as the controller and view's name come from the action name (controller function).

{% embed url="https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-view?view=aspnetcore-9.0&tabs=visual-studio" %}
How to add view
{% endembed %}

```csharp
return View()
return View("name")
```

Lastly there is the model. Models are the representation of a table.&#x20;

{% embed url="https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-model?view=aspnetcore-9.0&tabs=visual-studio" %}
How to add Model
{% endembed %}

