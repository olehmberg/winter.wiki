WInte.r is equipped with an elaborated logging concept to track events and results during the whole data integration lifecycle. Thereby the user is informed about the current status of the data integration at all times, so that improvements can be easily spotted to accelerate quality and speed of the data integration process.

# Event Logging
The event logging makes use of the logging framework [log4j2](https://logging.apache.org/log4j/2.x/manual/index.html) by using its API to track events. On top of this API, WInte.r provides four defined predefined logging options (Set LogLevel to trace or info and write the log to console or to console and file). The WinterLogManager serves as an interface as defined below:

```/*
 * Trace Options:
 * 		default: 	level INFO	- console
 * 		trace:		level TRACE     - console
 * 		infoFile:	level INFO	- console/file
 * 		traceFile:	level TRACE	- console/file
 *  
 * To set the log level to trace and write the log to file and console, 
 * retrieve the "traceFile" logger as follows:
 *   private static final Logger logger = WinterLogManager.getLogger("traceFile");
 */
private static final Logger logger = WinterLogManager.getLogger();
```
By retrieving a dedicated logger the corresponding logging configuration is used during the data integration process.
The different loggers and appenders are defined in the [log4j2.xml](https://github.com/olehmberg/winter/blob/logging/winter-framework/src/main/resources/log4j2.xml). Customized logging configurations as described by the [log4j2 reference](https://logging.apache.org/log4j/2.x/manual/layouts.html) to for example trace the calling method's name.

# Result Logging
## Blocking
```
blocker.setMeasureBlockSizes(true);
blocker.writeDebugBlockingResultsToFile
        ("usecase/movies/output/debugResultsBlocking.csv");
```
## Matching
```
matchingRule.setCollectDebugResults(true);
matchingRule.writeDebugMatchingResultsToFile
        ("usecase/itunes/output/debugResultsMatchingRule.csv");
```
## Data Fusion
```
matchingRule.setCollectDebugResults(true);
matchingRule.writeDebugMatchingResultsToFile
        ("usecase/itunes/output/debugResultsMatchingRule.csv");
```
