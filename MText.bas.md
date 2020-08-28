## Module `MText.bas`
_**Contains procedures to work with text stored in String variables and/or arrays**_  

created 2020-08-20  
by Sergey Frolov (pet-projects@sergey-frolov.ru)  
version 0.1 (2020-08-20)  
Provided under GNU General Public License  

#### References:   
  [[MSugar.bas]]  
 

### Contains:  
* [Function `hasOneOfKeywords()`](#Function-hasOneOfKeywords)
_Check if text contains one of the keywords stored in array_

* [Function `getTextAfter()`](#Function-getTextAfter) version: 0.1 (2020-08-20)
_Return the part of String after provided text
If provided text is not found, returns empty string_

* [Function `getTextBetween()`](#Function-getTextBetween) version: 0.1 (2020-08-20)
_Return the part of String between provided text markers
If markers is not found or in wrong order, returns "<NOT FOUND>"_

* [Function `parse()`](#Function-parse) version: 0.1 (2020-08-28)
_Parsing parts of the target text between markers to array.
Puts "<NOT FOUND>" value if markers is not found._

* [Function `parseRecords()`](#Function-parseRecords) version: 0.1 (2020-08-28)
_Parsing parts of the target text between markers to array for table-like text (for example, web-pages).
Puts "<NOT FOUND>" value if markers is not found._


----


### Function `hasOneOfKeywords()`  
_Check if text contains one of the keywords stored in array_
#### Parameters:  
`text` - Source text  
`arrKeyWords` - Array with keywords  
`inversion` - Optional. True if we have to invert function result  

#### Returns:  
True if text contains ANY of the keywords and False if not. Function can be inverted

----

### Function `getTextAfter()`  
_Return the part of String after provided text
If provided text is not found, returns empty string_
version 0.1 (2020-08-20)  

For example:
<pre><code>
    strVar = getTextAfter("My name is John Dow","is ")
</code></pre>
Results:  
    strVar = "John Dow"  

#### Parameters:  
`fromText` - Source text  
`afterText` - Text to split source text and take the part after it

#### Returns:  
Part of String after provided text  

----

### Function `getTextBetween()`  
_Return the part of String between provided text markers
If markers is not found or in wrong order, returns "<NOT FOUND>"_
version 0.1 (2020-08-20)  

For example:
<pre><code>
    strVar = getTextAfter("My forename is John, surname is Dow","forename is ", ", surname is")
</code></pre>
Results:  
    strVar = "John"  

#### Parameters:  
`fromText` - Source text  
`startMarker` - Text to split source text and take the part after it  
`endMarker` - Text to split source text and take the part before it  

#### Returns:  
Part of String between provided markers

----

### Function `parse()`  
_Parsing parts of the target text between markers to array.
Puts "<NOT FOUND>" value if markers is not found._
version 0.1 (2020-08-28)  

For example:
<pre><code>
          targetStr = "My name is John, I'm 17. I like football."
          
          Dim arrTokens() As String
          Dim arrResults() As String
          ReDim arrTokens(3)

          arrTokens(1) ="name is |,"
          arrTokens(2) ="I'm |."
          arrTokens(3) ="I like |."
          
          vals = parse(targetStr, arrTokens, arrResults)
          
</code></pre>
 Results:  
        vals = 3  
        arrResults(1) = "John"  
        arrResults(2) = "17"  
        arrResults(3) = "football"  

#### Parameters:  
`textToParse` - Target text    
`arrTokens` - Array with text markers in format "StartMarkerText|EndMarkerText"   
`arrResults` - Array to save found values  

#### Returns:  
Number of found values and array with parsed String values  


----

### Function `parseRecords()`  
_Parsing parts of the target text between markers to array for table-like text (for example, web-pages).
Puts "<NOT FOUND>" value if markers is not found._
version 0.1 (2020-08-28)  

For example:
<pre><code>
         targetStr = " _
                      id = 1; value=""admin"" _
                      id = 2; value=""user"" "
         
         Dim arrTokens() As String
         Dim arrResults() As String
         ReDim arrTokens(3)
         
         arrTokens(1) ="id = |;"
         arrTokens(2) ="value=""|""."
         
         vals = parseRecords(targetStr, arrTokens, arrResults)
</code></pre>
Results:  
        vals = 2  
        arrResults(1,1) = "1"  
        arrResults(1,2) = "admin"  
        arrResults(2,1) = "2"  
        arrResults(2,2) = "user"  

#### Parameters:  
`textToParse` - Target text    
`arrTokens` - Array with text markers in format "StartMarkerText|EndMarkerText"   
`arrResults` - Two-dimentional array to save found values    

#### Returns:  
Number of records found and array with parsed String values  