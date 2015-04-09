Collecting logs from Owin applications
==============================

For now there is no special implementation of `ILogger` or `ILoggerFactory` in the DiagnosticsKit. But in the Owin package there is a default `DiagnosticsLogger` and `DiagnosticsLoggerFactory` based on System.Diagnostics tracing. To collect logs from Owin applications you may then add **Microsoft.Owin** trace source to your application config file and configure a [DiagnosticsKitTraceListener](log-collection-libs) for it.