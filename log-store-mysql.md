## Storing logs in the MySql database ##

### Configuration ###

In order to use MySql database as a store for your logs the following section must be added to the Diagnostics Castle web.config:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="mySqlLogStore" type="LowLevelDesign.Diagnostics.LogStore.MySql.MySqlConfigSection, LowLevelDesign.Diagnostics.LogStore.MySql" />
  </configSections>
  ...
  <mySqlLogStore connectionStringName="mysqlconn" />
</configuration>
```

`connectionStringName` must be a name of an existing connection string to a MySql database. The user assigned to the connection should have rights to create/alter/drop tables. These rights are required as the MySql log store will automatically create log tables when processing log events. On start it will create an **appstat** table for storing last application statuses (one row per application) - this table is then use to quickly retrieve data for the application grid. Other tables are application-specific: 

- **applog_{hash}** for storing log data (such as log message, exception, etc.)
- **perflog_{hash}** for storing performance data (such as CPU and memory usage)

`{hash}` is an MD5 hash of the application path (applications are always identified by their paths).

### Maintenance ###

Each application table is daily partitioned and needs to be regularly maintained (there is a special `Maintain` method in the log store implementation). Time to keep logs is configurable per application.