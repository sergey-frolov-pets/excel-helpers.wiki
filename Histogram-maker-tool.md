**[Tool](https://github.com/sergey-frolov-pets/excel-helpers/tree/master/tools/histogram_maker)** for playing with data ranges to create nice-looking histogram charts.
![Histogram maker tool](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/histogram_maker.png)
1. Open the sheet `Data` and copy your data points into any of Columns starting from `Row 1`  
2. Go back to the sheet `Histogram` and enter your `data column name` from the sheet `Data` into cell `D2`
3. You have two `Manual` histograms to play with (you can change `Min value`, `Max value` and `Step of histogram` in cells `H3:J4`), one `Auto` histogram, built based on statistics formulas and you also can enter histogram points manually in columns `X`,`Y`.
4. After preparation of histogram(s) you need, you can copy any of four options from `Rows 22-39` and paste them directly to the Think-Cell diagram or other BI tools. You can also see data set statistics in cells `G7:L7`.
> _NOTE: This tool is based on [Sturges' formula](https://en.wikipedia.org/wiki/Histogram#Sturges'_formula)_