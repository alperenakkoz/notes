# Working with Database

You need a ORM (Object–relational mapping) tool to connecting your models to database. Most of the time you will use [entity framework](https://learn.microsoft.com/en-us/ef/core/).

<pre class="language-csharp"><code class="lang-csharp"><strong>var builder = WebApplication.CreateBuilder(args);
</strong>builder.Services.AddDbContext&#x3C;MvcMovieContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("MvcMovieContext") ?? throw new InvalidOperationException("Connection string 'MvcMovieContext' not found.")));
</code></pre>

You need to use AddDbContext and give ConnectionString as a option with appropriate Database. ConnectionString will be written in appsettings.json

```json
"ConnectionStrings": {
  "MvcMovieContext": "Server=(localdb)\\mssqllocaldb;Database=MvcMovieContext-4ebefa10-de29-4dea-b2ad-8a8dc6bcf374;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```



Models represents the table and to use them as a table you need these for EntityFrameworkCore because on itself the model does nothing. Extend the class with IdentityDbContext and use dependency injection in the constructor. To use your models as tables you define them as DbSet.<br>

```csharp
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
using Library.ViewModels;
using Library.Models;

namespace Library.Models
{
    public class AppDbContext : IdentityDbContext<LibraryUser>
    {
        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) 
        {
            
        }
        public DbSet<Books> Books { get; set; } //name = tableName
        public DbSet<Author>  Author { get; set; }
        public DbSet<BookAuthors> BookAuthors { get; set; }
        public DbSet<BookTranslator> BookTranslator { get; set; }
        public DbSet<BookLanguage> BookLanguage { get; set; }
        public DbSet<Category> Category { get; set; }
        public DbSet<Library.Models.Publisher> Publisher { get; set; } = default!;
        public DbSet<Library.Models.Translator> Translator { get; set; } = default!;
        public DbSet<WaitList> WaitList { get; set; }
        public DbSet<Rent> Rent { get; set; }
        public DbSet<Hold> Hold { get; set; }
        public DbSet<Notification> Notification { get; set; }
        public DbSet<Comments> Comments { get; set; }
    }
}
```

[https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/working-with-sql?view=aspnetcore-9.0&tabs=visual-studio](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/working-with-sql?view=aspnetcore-9.0&tabs=visual-studio)
