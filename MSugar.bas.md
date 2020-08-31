## Module `MSugar.bas`
_**Contains support functions and procedures to simplify VBA coding**_  

created 2020-08-20  
by Sergey Frolov (pet-projects@sergey-frolov.ru)  
version 0.1 (2020-08-20)  
Provided under GNU General Public License  

#### References:   
none

### Contains:  
* [Sub `incr()`](#Sub-incr)
_Replaces code like i=i+1, or i=i+value.  
Can be used not only for Numbers_

* [Sub `addToArray()`](#Sub-addToArray)
_Add new element to the end of dynamic array. Array starts from index 1_

* [Sub `removeFromArray()`](#Sub-removeFromArray)
_Remove element with target index from dynamic array_


----

### Sub `incr()`  
_Replaces code like i=i+1, or i=i+value
can be used not only for Numbers_

For example:
<pre><code>

 i=1
 incr i ' i = 2

 n=0.5
 incr n, 0.3 ' n = 0.8

 s="Hello, "
 incr s, "World!" ' s = "Hello, World!"

</code></pre>


----

### Sub `addToArray()`  
_Add new element to the end of dynamic array. Array starts from index 1_

#### Parameters:  
`arr` - target array

`newElement` - new element


----

### Sub `removeFromArray()`  
_Remove element with target index from dynamic array_

#### Parameters:  
`arr` - target array

`Index` - target index of the element to be deleted


----