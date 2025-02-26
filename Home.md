* Data/information should be
  * accessible
  * understandable by business
  * credible


* If two performance measures have the same name, they must mean the same thing. 

### Dimensional Modelling
* Dimensional modeling is widely accepted as the preferred technique for presenting analytic data
* It addresses two simultaneous requirements:
  * Deliver data that’s understandable to the business users
  * Deliver fast query performance.

* Example business - We sell products in various markets and measure our performance over time.
   Dimensional designers listen carefully to the emphasis on product, market, and time.

* third normal form (3NF) models seek to remove data redundancies.
* The industry sometimes refers to 3NF models as entity-relationship (ER) models.
* detailed, atomic information be loaded into a star schema; optional OLAP cubes are then populated from the star schema.

* Fact Table
  * You should strive to store the low-level measurement data resulting from a business process in a single dimensional model. 
  * The term fact represents a business measure.

