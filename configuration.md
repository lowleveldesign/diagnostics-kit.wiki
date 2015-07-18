## Diagnostics Castle configuration ##

Diagnostics Castle requires a database table to store applications configuration. Applications are identified by their paths and have nice names (for displaying in the grid). Additionally one of the configuration tables contains IIS setup data sent by the [Musketeer](musketeer). Diagnostics Castle communicates with the underlying database through the `IAppConfigurationManager` instance. Some log stores provide their own implementation of this class (for instance `MySqlConfigurationManager`) optimized for their data store. If your chosen log store does not have such an implementation you may use the default one (available in the **LowLevelDesign.Diagnostics.LogStore.Defaults** assembly). **It should be used only in single-instance mode** (more information about instance modes can be found [here](1.3.instance-modes)).


 You may use any database supporting ADO.NET (eg. SQL Server, SQL Server CE, SQLite, MySql etc.). The script for creating the table in SQL Server looks as follows:

```sql
create table Applications (
    PathHash binary(16) primary key,
    Path nvarchar(2000) not null,
    Name nvarchar(500) not null,
    IsExcluded bit not null
);
```

The ADO.NET connection in the web.config file must be named **configdb**, eg.:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <connectionStrings>
    <add name="configdb" connectionString="Server=(localdb)\v11.0;Database=diagconf;Integrated Security=true;" providerName="System.Data.SqlClient" />
  </connectionStrings>
</configuration>
```

If not found, the application will throw a configuration exception: **'configdb' connection string is missing. Please add it to the web.config file.**

**REMARK:** for better performance the applications configuration is cached. If you have multiple instances of Diagnostics Castle running behind a load balancer it may take up to 20 minutes for the changes to propagate.

### Applications settings ###

FIXME if application is excluded, logs won't be collected

FIXME apps with Paths longer than 2000 are not supported, max application name is 500
