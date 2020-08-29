## Module `MLogging.bas`
_**Provides logging capabilities to Excel spreadsheet using VBA**_  

created 2020-08-26  
by Sergey Frolov (pet-projects@sergey-frolov.ru)  
version 0.1 (2020-08-20)  
Provided under GNU General Public License  

#### References:   
[[MAccessors.bas]]  
[[MSugar.bas]]  

#### Local variables:  
`iStartFromCell` - Local variable to save starting cell for logging
  

### Contains:  
* [Sub `initLogging()`](#Sub-initLogging)
_Set starting cell for logging_

* [Sub `log()`](#Sub-log) version: 0.1 (2020-08-28)
_Copy/paste the Row of selected start cell and put there time, reporter, action and comments starting from start Cell_


----


### Sub `initLogging()`   
_Set starting cell for logging_

#### Parameters:   
`startCell` - cell from the row, which will be used for log() function
----

### Sub `log()`  
_Copy/paste the Row of selected start cell
and put there time, reporter, action and comments starting from start Cell_
version 0.1 (2020-08-28)  

For example:
<pre><code>
    log "first email recieved", "admin", "letter from the Customer", [A1]
    initLogging [A1]
    log "second email recieved", "admin"
</code></pre>
Results:  
  28.08.2020 13:15|second email recieved|admin  
  28.08.2020 13:00|first email recieved |admin|letter from the Customer  

#### Parameters:  
`action` - Action to be logged  
`who` - Reporter name or ID  
`comments` - Comments for the action  
`startCell` - Target cell  

----

