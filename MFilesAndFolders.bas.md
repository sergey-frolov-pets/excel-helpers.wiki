## Module `MFilesAndFolders.bas`
_**Contains procedures to work with files and folders**_  

created   
by Sergey Frolov (pet-projects@sergey-frolov.ru)  
version 0.1 (2020-08-20)  
Provided under GNU General Public License 

#### References:   
none  

### Contains:  
* [Function `chooseFileOrFolder()`](#Function-Name)
_Open dialog for selecting File or Folder_

* [Function `getFilesList()`](#Function-getFilesList) version: 0.1 (2020-08-28)
_Property to get the list of specified files from selected folder_

* [Function `fileExists()`](#Function-fileExists) version: 0.1 (2020-08-28)
_Check if file exists or not_

* [Function `folderExists()`](#Function-folderExists) version: 0.1 (2020-08-28)
_Check if folder exists or not_

* [Function `fileCreationDate()`](#Function-fileCreationDate) version: 0.1 (2020-08-28)
_Get file creation date_

* [Function `fileLastModifiedDate()`](#Function-fileLastModifiedDate) version: 0.1 (2020-08-28)
_Get the last modification date for the file_

* [Function `fileLastAccessedDate()`](#Function-fileLastAccessedDate) version: 0.1 (2020-08-28)
_Get the last access date for the file_

* [Function `loadFileToString()`](#Function-loadFileToString) version: 0.1 (2020-08-28)
_Put content of the file to String_

* [Sub `saveStringToFile()`](#Sub-saveStringToFile) version: 0.1 (2020-08-28)
_Create file which contains value of the String variable_


----


### Function `chooseFileOrFolder()`  
_Opens dialog for selecting File or Folder_
#### Parameters:  
`dialogTitle` - Title for dialog window

`chooseFolder` - Optional. False for file selection (by default), or True for folder selection

`initialFileName` - Optional. Dialog will open path to this file and select it by default

`extensions` - Optional. Excel extensions by default.
You can use keywords:  
"macro" for *.xlsm files,  
"xlsx" for *.xlsx file, or  
provide your extensions in format "Description1|*.ext1;Description2|*.ext2..."

#### Returns:  
Full path to selected file or folder
or empty string if nothing was selected

----

### Function `getFilesList()`  
_Property to get the list of specified files from selected folder_
version 0.1 (2020-08-28)  

For example:  
<pre><code>  
     Dim myArray as Variant
     myArray = getFilesList("C:\MyProjects\Reports\","*.docx;*.pdf",True)
</code> </pre>
Results:  
    Array myArray() will contain the list of full paths to ALL files with extensions  
    *.docx and *.pdf from the folder C:\MyProjects\Reports\ including subfolders.  
  
#### Parameters:  
`folderName` - Target folder for file search

`fileExtensions` - Optional. Function will return all files by default. List of file extensions in format "*.ext1;*.ext2;..."

`inclSubdirectories` - Optional. False by default. If True - function will include sub directories to search.

#### Returns:  
Array of full paths for specified files

----

### Function `fileExists()`  
_Check if file exists or not_
version 0.1 (2020-08-28)  
#### Parameters:  
`fullPathFileName` - Full path to the target file.

#### Returns:  
True if file exists, False if not.

----

### Function `folderExists()`  
_Check if folder exists or not_
version 0.1 (2020-08-28)  
#### Parameters:  
`folderFullPath` - Full path to the target folder.

#### Returns:  
True if folder exists, False if not.

----

### Function `fileCreationDate()`  
_Get file creation date_
version 0.1 (2020-08-28)  
#### Parameters:  
`fullPathFileName` - Full path to the target file

#### Returns:  
Date of file creation

----

### Function `fileLastModifiedDate()`  
_Get the last modification date for the file_
version 0.1 (2020-08-28)  
#### Parameters:  
`fullPathFileName` - Full path to the target file

#### Returns:  
Date of the last modification

----

### Function `fileLastAccessedDate()`  
_Get the last access date for the file_
version 0.1 (2020-08-28)  
#### Parameters:  
`fullPathFileName` - Full path to the target file

#### Returns:  
Date of the last access

----

### Function `loadFileToString()`  
_Put content of the file to String_
version 0.1 (2020-08-28)  
#### Parameters:  
`fullPathFileName` - Full path to the target file

#### Returns:  
Content of the target file

----

### Sub `saveStringToFile()`  
_Create file which contains value of the String variable_

version 0.1 (2020-08-28)  
#### Parameters:  
`strContent` - Source String variable

`fullPathFileName` - Full path to the target file


----

