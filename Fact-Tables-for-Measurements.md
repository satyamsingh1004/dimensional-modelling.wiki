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
* Imagine a fact table as a record of "events" in your business, like sales, inventory changes, or patient visits. The "grain" of a fact table is how 
  detailed each "event" is recorded. These events can be categorized into three main types based on how they capture time:
  1. Transaction Grain: Think of it like a receipt. Each row in the fact table represents a single, individual event that happened at a specific point 
     in time. Example: Every time a customer buys something, a new row is added to the "Sales" fact table, recording what was bought, when, and by 
     whom. Key Feature: Very detailed, captures events as they occur.
  2. Periodic Snapshot Grain: Think of it like a daily or monthly report. Each row in the fact table represents a summary or a "snapshot" of the state 
     of something at a specific point in time (like the end of a day, month, or year).
     Example: An "Inventory Snapshot" fact table might record the quantity of each product in stock at the end of each day. It doesn't show every 
     individual stock change, just the final amount.
     Key Feature: Summarizes data at regular intervals, showing the state of something at a specific point in time.
  3. Accumulating Snapshot Grain:
     Think of it like a progress tracker for a process. Each row in the fact table represents a stage or status of a process that has a defined 
     beginning and end.
     Example: An "Order Fulfillment" fact table might track the progress of each order, with columns showing the dates when the order was placed, 
     shipped, and delivered. The row is updated as each stage is completed.
     Key Feature: Tracks the progress of a process over time, with each row being updated as the process advances.
     In simpler terms: 
     Transaction: Every single action recorded.
     Periodic Snapshot: State of something at a specific time.
     Accumulating Snapshot: Progress of a process through its life cycle.
     These three categories help you understand how time is represented in your fact tables, which is crucial for analyzing business data effectively.
     Transaction grain fact tables are the most common. 

### Examples
1. ![image](https://github.com/user-attachments/assets/5b987255-73a5-4c31-9c8a-a07313747431)

### Types
  * semi-additive
    Semi-additive facts, such as account balances, cannot be summed across the time dimension.
  * non-additive
    * Non-additive facts, such as unit prices, can never be added. You are forced to use counts and averages

### Important Notes
* You access the fact table via the dimension tables joined to it.

### Primary Key
* The fact table generally has its own primary key composed of a subset of the foreign keys. This key is often called a composite key. Every table that has a composite key is a fact table. Fact tables express many-to-many relationships. All others are dimension tables. There are usually a handful of dimensions that together uniquely identify each fact table row. After this subset of the overall dimension list has been identified, the
rest of the dimensions take on a single value in the context of the fact table row’s primary key. 
