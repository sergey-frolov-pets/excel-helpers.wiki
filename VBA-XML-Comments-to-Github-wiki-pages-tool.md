**[Tool](https://github.com/sergey-frolov-pets/excel-helpers/tree/master/tools/vba_xml_comments_to_github_wiki)** for generating Github markdown wiki-pages from VBA modules which contain XML comments.  
  
_Based on **[Microsoft recommendations](https://docs.microsoft.com/en-us/dotnet/visual-basic/reference/language-specification/documentation-comments)** for documenting VBA code._
  
![Tool](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/xml_comments_2_wiki.png)  
### Instructions:
  
1. Choose the folder with files exported from VBA project which contain XML Comments.
You can export VBA-files manually, or using VBA-tools like https://rubberduckvba.com/  
_Current folder of this file will be used by default_  
  
2. Choose target folder where `*.md` wiki-files will be stored.  
Wiki-file names will be in format `source_vba_file.ext.md` (i.e. `Main.bas` -> `Main.bas.md`)  
_Folder from action #1 will be used by default_  
  
3. Press `Extract XML comments` button to extract the comments to wiki-files.

4. Open target folder by clicking to the link generated after extraction.

5. Copy wiki-pages to your GitHub-project wiki-folder https://www.github.com
  
### Notes:
* Install any snippet tools for using XML-Comments templates into your VBA code.  
_For example, it can be any tool with hot-key replace function like [MZ-Tools](https://www.mztools.com/) or [Mahou](https://github.com/BladeMight/Mahou)_  
  
* **IMPORTANT!** You can use templates from `XMLCommentTemplates` sheet, OR change the VBA-code in Class modules to parse your own templates.

