# Working with Database

An **ORM** (Object–Relational Mapper) connects your C# models to a relational database. In .NET, the standard choice is [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/).

## Registering the DbContext

Register your `DbContext` in `Program.cs` using `AddDbContext` and pass the database provider along with the connection string from `appsettings.json`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<MvcMovieContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("MvcMovieContext")
            ?? throw new InvalidOperationException("Connection string 'MvcMovieContext' not found.")));
```

Define the connection string in `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "MvcMovieContext": "Server=(localdb)\\mssqllocaldb;Database=MvcMovieContext-4ebefa10-de29-4dea-b2ad-8a8dc6bcf374;Trusted_Connection=True;MultipleActiveResultSets=true"
  }
}
```

## Defining the DbContext

On its own, a model class does not map to a database table. Create a context class inheriting from `DbContext` (or `IdentityDbContext<TUser>` when using ASP.NET Core Identity), accept `DbContextOptions` via constructor dependency injection, and expose each entity model as a `DbSet<T>` property:

```csharp
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
using Library.Models;

namespace Library.Models
{
    public class AppDbContext : IdentityDbContext<LibraryUser>
    {
        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
        {
        }

        public DbSet<Books> Books { get; set; } // Property name = table name by convention
        public DbSet<Author> Author { get; set; }
        public DbSet<BookAuthors> BookAuthors { get; set; }
        public DbSet<BookTranslator> BookTranslator { get; set; }
        public DbSet<BookLanguage> BookLanguage { get; set; }
        public DbSet<Category> Category { get; set; }
        public DbSet<Publisher> Publisher { get; set; } = default!;
        public DbSet<Translator> Translator { get; set; } = default!;
        public DbSet<WaitList> WaitList { get; set; }
        public DbSet<Rent> Rent { get; set; }
        public DbSet<Hold> Hold { get; set; }
        public DbSet<Notification> Notification { get; set; }
        public DbSet<Comments> Comments { get; set; }
    }
}
```

## Source

- [Work with a database in ASP.NET Core MVC (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/working-with-sql?view=aspnetcore-9.0&tabs=visual-studio)
