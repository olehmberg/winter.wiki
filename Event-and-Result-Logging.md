WInte.r is equipped with an elaborated logging concept to track events and results during the whole data integration lifecycle. Thereby the user is informed about the current status of the data integration at all times, so that improvements can be easily found to improve quality and speed of the data integration process.

# Event Logging
The event logging makes use of the logging framework [log4j2](https://logging.apache.org/log4j/2.x/manual/index.html) by using its API to track events. On top of this API WInte.r provides four defined logging options, which enables the user to set the log level to either trace (verbose logging) or info and to possibly track changes in a file and on the console. Therefore, the WinterLogManager serves as an interface as defined below:

```/*
 * Trace Options:
 * 		default: 	level INFO	- console
 * 		trace:		level TRACE     - console
 * 		infoFile:	level INFO	- console/file
 * 		traceFile:	level TRACE	- console/file
 */
private static final Logger logger = WinterLogManager.getLogger();
//private static final Logger logger = WinterLogManager.getLogger("traceFile");
```
By retrieving a dedicated logger the corresponding logging configuration is used during the data integration process.
The different loggers and appenders are defined in the [log4j2.xml](https://github.com/olehmberg/winter/blob/logging/winter-framework/src/main/resources/log4j2.xml). Customized logging configurations as described by the [log4j2 reference](https://logging.apache.org/log4j/2.x/manual/layouts.html) to for example trace the calling method's name can be defined here.

# Result Logging
## Blocking
## Matching
## Data Fusion
