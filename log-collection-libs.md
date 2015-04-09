Collecting logs from logging libraries
=============================

NLog
------

In order to send NLog log events to the Diagnostics Castle you need to install **LowLevelDesign.Diagnostics.Harvester.NLog** nuget package in your applicaiton. Then you only need to add the following sections to your application configuration file (or nlog.config):

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="nlog" type="NLog.Config.ConfigSectionHandler, NLog"/>
  </configSections>
  <nlog throwExceptions="true">
    <extensions>
      <add assembly="LowLevelDesign.Diagnostics.Harvester.NLog" />
    </extensions>
    <targets>
      <target name="diag" type="DiagnosticsKit" diagnosticsCastleUrl="http://your-diagnostics-castle-url"
              layout="${longdate}|${processid}(${threadid})|${logger}|${uppercase:${level}}|${message}${onexception:|Exception occurred\:${exception:format=tostring}}" />
    </targets>
    <rules>
      <logger name="*" minLevel="Trace" writeTo="diag" />
    </rules>
  </nlog>

</configuration>
```

Adjust logger levels and set the Diagnostics Castle url to a valid one and NLog log events should start appearing in the diagnostics log viewer.

log4net
---------

In order to collect log4net logs in the Diagnostics Castle you need to install the **LowLevelDesign.Diagnostics.Harvester.log4net** nuget package and add the following settings to your application configuration file:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="log4net" type="log4net.Config.Log4NetConfigurationSectionHandler, log4net" />
  </configSections>
  <log4net>
    <appender name="diag" type="LowLevelDesign.Diagnostics.Harvester.log4net.DiagnosticsKitAppender, LowLevelDesign.Diagnostics.Harvester.log4net" >
      <diagnosticsCastleUrl value="http://your-diagnostics-url" />
      <layout type="log4net.Layout.PatternLayout">
        <conversionPattern value="%date [%thread] %-5level %logger [%ndc] - %message%newline" />
      </layout>
    </appender>
    <root>
      <level value="INFO" />
      <appender-ref ref="diag" />
    </root>
  </log4net>
</configuration>
```

Adjust logger parameters to your needs, set the Diagnostics Castle url to a valid one and log4net logs should appear in the diagnostics logs viewer.

System.Diagnostics
-------------------------

Install **LowLevelDesign.Diagnostics.Harvester.SystemDiagnostics** nuget package in your application. Then add the following section to your application configuration file:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuation>
  ...
  <system.diagnostics>
    <trace autoflush="true">
      <listeners>
        <add name="diag" />
      </listeners>
    </trace>
    <sharedListeners>
      <add name="diag" type="LowLevelDesign.Diagnostics.Harvester.SystemDiagnostics.DiagnosticsKitTraceListener, LowLevelDesign.Diagnostics.Harvester.SystemDiagnostics"
           initializeData="http://your-diagnostics-castle-url" />
    </sharedListeners>
    <sources>
      <source name="TestSource" switchValue="Verbose">
        <listeners>
          <add name="diag" />
        </listeners>
      </source>
    </sources>
  </system.diagnostics>
  ...
</configuration>
```

Replace the `TestSource` with a trace source name used in your application and set the Diagnostics Castle url to a valid one. Of course you may also add other trace sources. The following configuration will send logs to the Diagnostics Castle for both `Trace.Write` calls as well as `TraceSource` events, eg.:

```csharp
TraceSource logger = new TraceSource("TestSource");
logger.TraceEvent(TraceEventType.Information, 0, "test-system.diagnostics-tracesource");

Trace.WriteLine("test-system.diagnostics-trace");
```