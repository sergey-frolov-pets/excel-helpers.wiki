**[VBA framework](https://github.com/sergey-frolov-pets/excel-helpers/tree/master/frameworks/vba-omni-logger)** for **logging events and/or errors** from your VBA-code into txt/csv files, Excel range or VBA Immediate window.
									
### Framework consists of:

`COmniLogger.cls` **OmniLogger object** for logging events from VBA code<br>										
`MOmniLogger.bas` OPTIONAL wrapper functions to simplify usage of OmniLogger object and compact code<br>										
`MSupport.bas`	functions from [Excel helpers snippets](https://github.com/sergey-frolov-pets/excel-helpers/tree/master/snippets), which necessary for OmniLogger framework<br>										

													
### OmniLogger object (see `COmniLogger.cls`) contains next methods and properties:

**Methods**<br>													
`initLog`	creates new logging stream (logDebug, logRange, logTXT/logCSV) with additional options (header,delimiter,timestamp, etc.). logTXT and logCSV are synonyms.<br>											
`openLog`	for logTXT/logCSV and logRange options starts log from beginning (deletes previous records and starts from record 1)<br>										
`appendLog`	for logTXT/logCSV and logRange options continues logging from the last position<br>										
`clear`	for logTXT/logCSV and logRange options deletes previous records for logDebug option add empty line to Immediate window<br>									
`logHeader`	records current log header (you can setup header using initLog() sub or change it via header() property)<br>											
`log`	records new log line - it can be one Value (.log Value_1), or ParamArray of Values (.log Value_1, Value_2, …, Value_N)<br>										
`logArray`	records new log line from array (.logArray arrayOfValues)<br>											
`closeLog`	closes log-file for options logTXT/logCSV<br>

**Properties**<br>											
`currentRowInLog`	_read/write_	current line counter - for option logRange can be changed to continue logging from another row<br>									
`header`	_read/write_	record current header (can be repeated as many times as necessary)<br>										
`delimiter`	_read/write_	current values separator for record line<br>										
`isAppendMode`	_read only_	property to check logging mode (new or append)<br>										
`withTimestamp`	_read/write_	adds now() timestamp before the first value into each line if is True<br>										
`timestampFormat`	_read/write_	set timestamp format, "yyyy-mm-dd hh:nn:ss" by default<br>									
`logTarget`	_read only_	path to log. File name for logTXT/logCSV, cell address for _logRange_ and "Immediate window" text for _logDebug_<br>									

													
### How to test examples:	
1. Press `ALT+F11` to open VBA IDE												
2. Go to `MTests.bas`												
3. Run procedure `testOmniLogger()` to see how it works (comment/uncomment necessary log stream init procedure before run)												

													
### How to use OmniLogger framework in project:
Just copy modules `COmniLogger.cls`, `MSupport.bas` and `MOmniLogger.bas` (if necessary) from current project and start logging your events.