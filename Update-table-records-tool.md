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