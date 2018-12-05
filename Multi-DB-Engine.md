# Description
Multi DB engine provides an ability to store Manager data in multiple DB engines, all this with just a config change and restart. Adding a new provider is possible, however, needs some coding.

## Adding new DbContext
When adding new DbContext, you will need to add code to a couple places in MobileManager. Generally, all DbContexts are stored in **MobileManager.Database.DatabaseContext** namespace.
### Adding DbContext to EF
First, you need to register your context to EF. This is done in Startup.cs by extending current Fluent API call.
```csharp
services.AddEntityFrameworkMultiDb()
        .AddDbContext<DeviceContext>()
        .AddDbContext<ReservationsQueueContext>()
        .AddDbContext<ReservationsAppliedContext>()
        .AddDbContext<ConfigurationContext>()
        .AddDbContext<AppiumContext>();
```
### Adding DB provider mapping for your context
One issue comes with supporting Multiple DB provider - different naming conventions. In order to have your class stored properly with any provider, you will need to create a mapping file, named the same as your class, and override OnModelCreating() method in your DbContext.
```csharp
public class ReservationQueueContext: DbContext 
{
    public DbSet<Reservation> Students { get; set; }
        
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
         modelBuilder = DbMappingProvider.GetMapping<Reservation>(modelBuilder);
    }
}
```

### DB Mapping file
The mapping file is used by mapping provider to determine correct mapping to database table and columns. It can always be altered if you wish to name your tables and column differently. Also if you add new DB provider, you be required to add it to all of the mappings files.

In order for the mapping provider to identify your file correctly, the file has to be named **the same way and your class**. All the files have to be stored in the path defined in **dbconfig.json::DbMappingFilesPath**

``` json
{
  "TableNames": {
    "MsSql": "Reservation",
    "Sqlite": "Reservation",
    "PostgreSql": "reservation"
  },
  "PropertyMappings": [
    {
      "PropertyName": "Id",
      "Mappings": {
        "MsSql": "Id",
        "Sqlite": "Id",
        "PostgreSql": "id"
      }
    },
    {
      "PropertyName": "DateCreated",
      "Mappings": {
        "MsSql": "DateCreated",
        "Sqlite": "DateCreated",
        "PostgreSql": "date_created"
      }
    },
    {
      "PropertyName": "Available",
      "Mappings": {
        "MsSql": "Available",
        "Sqlite": "Available",
        "PostgreSql": "available"
      }
    },
    {
      "PropertyName": "FailedToApply",
      "Mappings": {
        "MsSql": "FailedToApply",
        "Sqlite": "FailedToApply",
        "PostgreSql": "failed_to_apply"
      }
    }
  ]
}
```