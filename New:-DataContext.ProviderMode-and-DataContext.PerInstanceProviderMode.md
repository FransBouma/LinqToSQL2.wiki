# New feature

To set the provider mode in which Linq to Sql 2 should operate, it no longer obtains the database version from the database before every call, it now uses a `ProviderMode`. This `ProviderMode` is set with a default by the database provider itself and you can override this default either per application (using the static field) or per `DataContext` instance. 

## DataContext.ProviderMode
This is a static field which defines the providermode value to use for all `DataContext` instances. By default it isn't set to a value, so the default of the provider to use is used instead. The 

## DataContext.PerInstanceProviderMode
This is an instance property which is initialized with the value set in `DataContext.ProviderMode`. When setting this property will overwrite the set providermode of the provider used by DataContext.

## Provider Enums and Defaults per database
SQL Server: enum: `SqlServerProviderMode` and the default is SqlServerProviderMode.Sql2008
