# New feature

To set the provider mode in which Linq to Sql 2 should operate, it no longer obtains the database version from the database before every call, it now uses a `ProviderMode`. This `ProviderMode` is set with a default by the database provider itself and you can override this default either per application (using the static field) or per DataContext instance. 

## DataContext.ProviderMode
This is 

## For SQL Server, the 