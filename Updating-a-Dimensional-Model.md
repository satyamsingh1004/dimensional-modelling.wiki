* With dimensional models, you can add completely new dimensions to the schema as long as a single value of that dimension is defined for each existing 
  fact row. 
* you can add new facts to the fact table, assuming that the level of detail is consistent with the existing fact table
* You can supplement preexisting dimension tables with new, unanticipated attributes. In each case, existing tables can be changed in place either by 
  simply adding new data rows in the table or by executing an SQL ALTER TABLE command. Data would not need to be reloaded, and existing BI applications 
  would continue to run without yielding different results.
