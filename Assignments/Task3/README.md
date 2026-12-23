FreshCart Data Warehouse Project

About the Project

This project examines why FreshCart needs a decision-support system, proposes a data warehouse architecture and designs a star schema for sales analysis.

Project Files

FreshCart_Task1_v2.pdf presents ten business questions with their measures and dimensions, compares the operational and decision-support systems and defines what the warehouse must support.

FreshCart_Task2.pdf contains the labelled architecture diagram and the justification for the selected design.

FreshCart_Task3.pdf contains the sales star schema, grain, measures, dimension hierarchies, keys, Returns fact table and table-creation statements.

Selected Architecture

FreshCart uses an enterprise data warehouse that feeds three dependent data marts: Sales and Marketing, Supply and Inventory, and Delivery Operations. Data passes through a staging area and ETL process before it reaches the warehouse. A metadata repository records sources, definitions and rules, while an OLAP server and reporting tools support analysis. This design gives all teams consistent figures and keeps heavy analysis away from daily transactions.

Sales Schema

The grain of the Sales fact table is one row for one product order line on a completed customer order. The Sales and Returns fact tables share the Date, Product, Store, Customer and Promotion dimensions. Returns also uses a Return Reason dimension.

Quantities and monetary totals are additive. Unit price, unit cost and percentages are non-additive. The Sales fact table has no semi-additive measure. Surrogate keys connect facts with dimensions, and changes to product, store and customer details are preserved as history.

Assumptions

FreshCart is treated as an online grocery retailer serving several cities. The business questions and source systems are based on this assumed scenario. Order volumes are illustrations, and warehouse data is loaded daily.

How to Read

Begin with Task 1 for the requirements, continue with Task 2 for the architecture and finish with Task 3 for the schema design. The table-creation statements were tested in SQLite.
