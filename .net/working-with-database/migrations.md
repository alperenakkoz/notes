# Migrations

**EF Core Migrations** keep your database schema in sync with your C# data models as they evolve, without losing existing data.

## Common Commands

### Create a Migration

```powershell
# Visual Studio (Package Manager Console)
Add-Migration InitialCreate
```

```bash
# .NET CLI
dotnet ef migrations add InitialCreate
```

### Apply Migrations to the Database

```powershell
# Visual Studio (Package Manager Console)
Update-Database
```

```bash
# .NET CLI
dotnet ef database update
```

### Remove the Latest Unapplied Migration

```powershell
# Visual Studio (Package Manager Console)
Remove-Migration
```

```bash
# .NET CLI
dotnet ef migrations remove
```

### Revert an Applied Migration and Remove It

First roll the database back to a previous migration, then remove the unwanted migration file:

```powershell
# Visual Studio (Package Manager Console)
Update-Database PreviousMigrationName
Remove-Migration
```

```bash
# .NET CLI
dotnet ef database update PreviousMigrationName
dotnet ef migrations remove
```

## Sources

- [Migrations Overview (Microsoft Learn)](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli)
- [EF Core .NET CLI Reference (Microsoft Learn)](https://learn.microsoft.com/en-us/ef/core/cli/dotnet)
- [EF Core Package Manager Console Reference (Microsoft Learn)](https://learn.microsoft.com/en-us/ef/core/cli/powershell)
