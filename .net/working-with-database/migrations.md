# Migrations

You need to connect your models to your database. You can do this with migrations.



[https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli)

Commands;

[https://learn.microsoft.com/en-us/ef/core/cli/dotnet](https://learn.microsoft.com/en-us/ef/core/cli/dotnet)

[https://learn.microsoft.com/en-us/ef/core/cli/powershell](https://learn.microsoft.com/en-us/ef/core/cli/powershell)

To create migration file

```
Add-Migration NameOfMigration //For Visual Studio
dotnet ef migrations add InitialCreate // .NET Core CLI
```

To update the database with latest migration:

```
Update-Database //For Visual Studio
dotnet ef database update // .NET Core CLI
```

To remove migration

```
//to remove the latest unapplied
Remove-Migration //For Visual Studio
dotnet ef migrations remove // .NET Core CLI

//to remove any changes
Update-Database MigrationName //it will be revert back to this (it's applied to DB)
Remove-Migration

dotnet ef database update MigrationName
dotnet ef migrations remove
```
