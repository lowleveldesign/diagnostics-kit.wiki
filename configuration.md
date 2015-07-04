## Diagnostics Castle configuration ##

### Configuration storage ###

Diagnostics Castle requires a database table to store applications configuration. Applications are identified by their paths and each application may be excluded (starts with this state) and have a nice name (for displaying in the grid). You may use any database supporting ADO.NET (eg. SQL Server, SQL Server CE, SQLite, MySql etc.). The script for creating the table in SQL Server looks as follows:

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

