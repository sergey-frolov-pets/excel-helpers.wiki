**[Tool](https://github.com/sergey-frolov-pets/excel-helpers/tree/master/tools/decision_maker)** for making decisions based on experts opinions.  
  
Solution is based on [Decision support systems](https://en.wikipedia.org/wiki/Decision_support_system) techniques and can easily be extended with multi-points scales, pair-estimation technique for experts or criteria, etc.  
  
Please, follow the next steps to answer your tough question(s).

  
## 1. Sheet `Criteria + Experts`
![Criteria + Experts](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/decision_making_criteria.png)  
a. Enter/edit the list of criteria to asses your options (if you do not know what to choose - collect ideas from your experts.  
_Add or delete rows with Criteria if necessary._  
  
b. Fill the list of experts and estimate how their opinion important for your decision.  
_Add or delete rows with Experts if necessary._  
  
c. Ask EACH expert (**strictly separately!**) to asses importance of each criterion.  
_Add or delete columns with Experts if necessary._
  
  

***

## 2. Sheet `Project...`
![Project](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/decision_making_project.png)  
a. Copy ANY sheet with project and rename it with short name of your option.  
_**IMPORTAINT!** Do not use white spaces between words in Sheet name (use `Project_1`, but not `Project 1`) - otherwise, formulas will not work_  
  
b. Criteria names will be taken from Sheet `Critera+Experts`.  
_Add or delete rows with Criteria by copy/paste rows if necessary._  
  
c. Asses each criterion using 5-points scale (5 - the best option).  
_You need to prepare clear rules, how to measure criteria and put them in written form on Sheet `Criteria+Experts`_  
  
d. Is a good idea to put any additional information about the option below the list with criteria.  
  
  

***

## 3. Sheet `Decision`
![Project](https://github.com/sergey-frolov-pets/excel-helpers/blob/master/wiki/decision_making_decision.png)  
a. Choose how many options can be included into final decision.  
  
b. Type OR copy sheet name of each option to the list.  
_Add or delete rows with Criteria by copy/paste rows if necessary._  
  
c. You will see rank of your options in column `Total score (0-5)`.  
  
d. Add comments, or review your assesments on other sheets if necessary.  