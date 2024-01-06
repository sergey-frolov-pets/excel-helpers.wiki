**[VBA framework](https://github.com/sergey-frolov-pets/excel-helpers/tree/master/frameworks/vba-profiler)** that allows you to monitor the runtime of your project's procedures with logging to txt/csv files, Excel range, VBA Immediate window or JSON file.
									
### Framework consists of:
`CProfiler.cls`	**VBA profiler object** for monitoring VBA code productivity<br>
`MProfiler.bas`	"Sugar" wrappers for VBA profiler object<br>								
`COmniLogger.cls` [OmniLogger object](https://github.com/sergey-frolov-pets/excel-helpers/tree/master/frameworks/vba-omni-logger) for logging events from VBA code<br>								
`CJSONWriter.cls` Class to create JSON files<br>
`MSupport.bas`	functions from [Excel helpers snippets](https://github.com/sergey-frolov-pets/excel-helpers/tree/master/snippets), which necessary for VBA Profiler framework<br><br>										
			
										
### VBA Profiler object (see `CProfiler.cls`) contains next key methods:	
![Public methods of VBA Profiler](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/vba-profiler-methods.png)<br>


### How to test examples:	
1. Press `ALT+F11` to open VBA IDE<br>
2. Go to `MTests.bas`<br>
3. Run procedure `testProfilerAndReportTypes()` to see how it works (comment/uncomment necessary log stream init procedure before run)<br>
**IMPORTANT!** Do not forget to **create 'logs' folder near `vba-profiler.xlsm`** to avoid errors related to files creation into this folder<br><br>


### How to use VBA Profiler framework in project:
**Just copy** five modules: `CProfiler.cls`, `MProfiler.bas`, `COmniLogger.cls`, `CJSONWriter.cls` and `MSupport.bas` to your project and you can start to measure your code productivity.<br><br>


### Typical code optimization workflow using VBA Profiler:
![code optimization workflow using VBA Profiler](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/vba-profiler-workflow.png)<br><br>


### Report types samples:
`toRange`:<br>
![report to Range](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/vba-profiler-torange.png)

`toJSON`:<br>
![report to JSON](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/vba-profiler-tojson.png)

`toTXT`:<br>
![report to TXT](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/vba-profiler-totxt.png)

`toCSV`:<br>
![report to CSV](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/vba-profiler-tocsv.png)

`toDebug` (parameter _inTabularForm_ = False):<br>
![report to Debug](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/vba-profiler-todebugfalse.png)

`toDebug` (parameter _inTabularForm_ = True):<br>
![report to Debug in tabular format](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/vba-profiler-todebugtrue.png)









































































