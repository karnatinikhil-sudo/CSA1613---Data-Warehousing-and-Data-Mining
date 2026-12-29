TASK 6: DATA CUBE AND OLAP OPERATIONS

Name: K. Nikhil
Register No: 192525307
Course: CSA1613 - Data Warehousing and Data Mining

About
This task models FreshCart's sales as a data cube and applies OLAP operations to business questions.

Dimensions and Hierarchies
Time: Day > Month > Quarter > Year
Product: Product > Category > Department
Store: Store > City > State
Customer Segment: Segment only

Cuboids
With hierarchies: 5 x 4 x 4 x 2 = 160
Without hierarchies: 2 x 2 x 2 x 2 = 16
Base cuboid: Day, Product, Store, Segment
Apex cuboid: Total sales, quantity and margin across all dimensions

OLAP Operations
1. Roll-up: Quarterly net sales by department.
2. Drill-down: Monthly category margin in Tamil Nadu for Q3 2026.
3. Slice: Customer segment spending by category in 2026.
4. Dice: Selected categories, cities, segments and quarters in 2026.
5. Pivot: Departments as rows and quarters of 2026 as columns.

Materialised Cuboids
A. Month, Category, Store, Segment
B. Month, Product, State, All Segments
C. Day, Category, Store, All Segments
D. Quarter, Department, State, Segment

These four summaries hold at most about 18% as many rows as the order-line data. They were chosen for their expected use, ability to answer other queries and manageable size.

Assumptions
Three years of data, 50,000 products, 60 categories, 12 departments, 120 stores, 6 states, 4 customer segments and 36.5 million order lines a year.

Files
FreshCart_Task6.pdf
FreshCart_Task6_simple.pdf
