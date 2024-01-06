[GUI Tool](https://github.com/sergey-frolov-pets/excel-helpers/tree/master/tools/update_table_records) for joining data from different Excel files.
<br>

> **IMPORTANT!!!** You will not be able to UNDO merge operation!!! Use this tool very carefully!

## What is about

Very common managerial task: need to merge several tables into one to get consolidated information
![tables merging example]((https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/update-table-example.png))<br>

In this case, you can think of each row of these tables as a record, and for consolidation purposes, the columns of these records can be divided into two groups:<br>
`ID columns` - The combination of data in these columns is **unique** to these workbooks (e.g. for the example above it can be columns A and B, which together create a unique Manager-Client "address" for each record).<br>						
`Data columns` - Columns containing data to be consolidated (column C for workbooks A and C and column D for workbook B).<br>									
<br>										
Run `UpdateTableRecordsFromOtherWorkbooks()` macro to open special consolidation form, which will help you to do this kind of operations.<br>										

## How to use `Update table records tool`
![tables merging workflow]((https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/update-table-workflow.png))<br>
1. Select SOURCE Workbook & sheet<br>					
2. Select TARGET Workbook & sheet<br>					
3. Choose configuration template, if you saved it before (see 20,21)<br>					
    or enter new configuration from scratch (you can save it later as new template, or update current configuration)<br>					
4. Enter ID columns for source workbook (they have create unique "address" for SOURCE and(!) TARGET workbooks<br>					
    (use symbols "," and ";" to separate columns and symbols ":" and "-" to enter intervals<br>					
    here couple examples: A, B-D, H | B;a;d:f,K<br>					
5. Enter DATA columns for SOURCE workbook (use the same notation as for IDs)<br>					
6. Enter start row for SOURCE Workbook (it will be 1 if you will skip this field)<br>					
7. Enter end row for SOURCE Workbook (it will be the last non-empty row for the first ID column if you will keep this field empty)<br>					
8-10. Repeat steps 4-6 for TARGET Workbook. Columns will be copied from SOURCE workbook if you will keep the fields empty<br>					
11. Enter end row for TARGET Workbook (it will be the last non-empty row for the first ID column if you will keep this field empty)<br>					
12. Choose this option to skip hidden SOURCE rows (e.g. when you want to filter SOURCE records)<br>					
13. Choose this option to copy new records (IDs, which are not in TARGET Workbook)<br>					
14. Choose this option to skip hidden TARGET rows (e.g. when you want to filter TARGET records, to update only part of it)<br>					
15. Choose this option if you do not want to change cells which are non-empty in TARGET Workbook<br>
16. Set amount of records for preview<br>
17. Press "Preview values" button to see which records were found and which records will be updated<br>
18. Choose this option to colorize cells in TARGET Workbook, which was updated by this macro<br>
It will be yellow color for any initial TARGET cells background colors, or magenta if it was yellow initialy<br>
19. Press "Update cells" button to copy records from SOURCE to TARGET Workbooks<br>
IMPORTANT!!! You will not be able to UNDO this operation!!! Use this macro very carefully!<br>
20,21. Press these buttons to create new or update current configuration template for use it in future (see 3)<br>
Templates will be saved on Sheet "config" of this workbook. You can enter some configuration templates manualy there.<br><br>					

## How to try: 
Use files `target.xlsx` & `source.xlsx` from the folder `\examples` to test the macro.<br>					
**HINT:** Change TARGET Start row to 10 to make IDs unique