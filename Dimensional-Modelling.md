* Dimensional modeling is widely accepted as **the preferred technique for presenting analytic data** because it addresses two simultaneous requirements:
  * Deliver data that’s understandable to the business users.
  * Deliver fast query performance.

* Business: "We sell products in various markets and measure our performance over time"
  Dimensions: product, market, and time.
  Fact/Measure: sales volume or profit 

  
![image](https://github.com/user-attachments/assets/54eccd09-2797-4004-98a2-a228aeea9ac0)

* A dimensional model contains the same information as a normalized model, but packages the data in a format that delivers user understandability, query
performance, and resilience to change.

* If your DW/BI environment includes either star schemas or OLAP cubes, it leverages dimensional concepts. Both stars and cubes have a common logical design with recognizable dimensions; however, the physical implementation differs.

* cubes deliver superior query performance because of the pre-calculations, indexing strategies, and other optimizations. 

### Important Points
* All the dimensional structures must be built using common, conformed dimensions. This is the basis of the enterprise data warehouse bus architecture.
* Data in the query-able presentation area of the DW/BI system must be dimensional, atomic (complemented by performance-enhancing aggregates), business 
  process-centric, and adhere to the enterprise data warehouse bus architecture.
  The data must not be structured according to individual departments’ interpretation of the data.




