# Description
In order to provide better configuration options, we decided not to put everything into a single config file. Instead, it is possible to create your own configuration classes meant to serve your own modules and enhancements.

## Adding new configuration class
If you wish to create a new configuration class, you should add it to MobileManager.Configuration project. It needs to implement an IConfiguration interface which requires to implement Load() and Clone(). You can choose whatever means to load your configuration. In case of Clone() method, it is up to you whether you wish your Configuration to be immutable or not.

### Implementing immutable configuration
If you wish for your Configuration to be immutable, you should implement your Clone() method in a way it always returns a new instance.

```csharp
public IConfiguration Clone()
{
      return new DbConfiguration
      {
          DefaultDbSchema = DefaultDbSchema,
          DbProvider = DbProvider,
          ConnectionStrings = new List<DbString>(ConnectionStrings),
          DbMappingFilesPath = DbMappingFilesPath
      };
}
```

## Using AppConfigurationProvider
All current configurations are registered and used from AppConfigurationProvider. Its implementation utilizes Load and Clone methods you implemented to make sure it returns always the same Configuration.

### Registering your configuration
In order to register your Configuration to the provider, use Register<T>() method in Startup.cs. You can chain call multiple registers.

```csharp
AppConfigurationProvider.Register<DbConfiguration>(@"ConfigFiles/dbconfig.json")
                        .Register<AppConfiguration>(@"ConfigFiles/appconfig.json");
```
### Getting your configuration
You can get your configuration with Get<T>() method.

```csharp
var dbConfiguration = AppConfigurationProvider.Get<DbConfiguration>();
```