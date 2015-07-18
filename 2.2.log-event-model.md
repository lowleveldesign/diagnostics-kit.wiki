## Log Record ##

Subsequent sections describe information pushed to the diagnostics board each time an event log is generated.

### General information ###

Field | Type | Description
-------|--------|---------------
**LoggerName** | `string` | the name of the logger which generated the log event
**LogLevel** | `ELogLevel` | verbosity level of the log, possible values are: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `CRITICAL`
**TimeUTC** | `datetime` | time when the log event was generated
**Message** | `string` | this is a custom message of the log event
**ExceptionType** | `string` | this is a short exception information (a full name) - sent only if the log event was triggered by an exception
**ExceptionMessage**|`string`| this is a message from the generated exception
**ExceptionAdditionalInfo**|`string`| this field contains additional information about the exception (such as stack trace, inner exception information etc.)
**CorrelationId** | `string` | identifier of the log context - used to group logs coming from different sources

### Server and application related information ###

Field | Type | Description
-------|--------|---------------
**Server** | `string` | the server name (it's usually the name of the machine which hosts the IIS server)
**ApplicationPath** | `string` | the full path of the application source code on the server
**ProcessId** | `numeric` | ID of the process generating the log
**ThreadId** | `numeric` | ID of the thread generating the log
**Identity**|`string`|Identity associated with the event which generated the log (usually it's identity of the process, but for some events it might the user which tries to access the application)

### Request related information (log events from web applications) ###

Field | Type | Description
-------|--------|---------------
**Host** | `string` | a value of the host header in the request
**LoggedUser** | `string` | currently logged user in the application
**HttpStatusCode** | `string` | it's an HTTP status returned to the client, additionally this field may contain a subcode (as defined in the IIS logs), eg. `404`, `404.1` etc.
**Url** | `string` | full url of the logged request
**Referer** | `string` | referer value from the request header
**Cookies** | `string` | all cookies sent by the client in the request
**ClientIP** | `string` | IP of the client
**RequestData**|`string`|first 1KB of data sent in HTTP request
**ResponseData**|`string`|first 1KB of data sent in HTTP response

### Windows Service related information ###


Field | Type | Description
-------|--------|---------------
**ServiceName** | `string` | service name
**ServiceDisplayName** | `string` | display service name

### Performance related information (log events from Muskeeter) ###

A list of **PerformaceCounterValue**'s:


Field | Type | Description
-------|--------|---------------
**CounterName** | `string` | name of the counter which provided the performance value
**Value** | `numeric` | value of the counter
