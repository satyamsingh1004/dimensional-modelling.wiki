* The fact table in a dimensional model stores the performance measurements resulting from an organization’s business process events. 
* The term fact represents a business measure
* Each row in a fact table corresponds to a measurement event.
* The data on each row is at a specific level of detail, referred to as the grain
* Business process measurement events translate into fact tables
* The idea that a measurement event in the physical world has a one-to-one relationship to a single row in the corresponding fact table is a bedrock 
  principle for dimensional modeling. 
* The most useful facts are numeric and additive, such as dollar sales amount. 
* It is theoretically possible for a measured fact to be textual; however, the condition rarely arises.
* In most cases, a textual measurement is a description of something and is drawn from a discrete list of values. The designer should make every 
  effort to put textual data into dimensions where they can be correlated more effectively with the other textual dimension attributes and consume much 
  less space.
* You should not store redundant textual information in fact tables. Unless the text is unique for every row in the fact table, it belongs in the 
  dimension table.
* if there is no sales activity for a given product, you don’t put any rows in the table. 
### Characteristics
* Fact tables tend to be deep in terms of the number of rows, but narrow in terms of the number of columns.

### Principles:
  * One of the core tenets of dimensional modeling is that all the measurement rows in a fact table must be at the same grain.

### Grain of the fact table
* all fact table grains fall into one of three categories: transaction, periodic snapshot, and accumulating snapshot. 

### Examples
1. ![image](https://github.com/user-attachments/assets/5b987255-73a5-4c31-9c8a-a07313747431)

### Types
  * semi-additive
    Semi-additive facts, such as account balances, cannot be summed across the time dimension.
  * non-additive
    * Non-additive facts, such as unit prices, can never be added. You are forced to use counts and averages
