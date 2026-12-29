Task 4: Comparison with a Snowflake Schema

Name: K. Nikhil
Register No: 192525307
Course: CSA1613 - Data Warehousing and Data Mining

About

This task compares FreshCart's star schema with a snowflake design for the Product and Store dimensions.

File

FreshCart_Task4.pdf contains the snowflake diagram, table definitions, storage calculations, join counts, SQL queries and the final design choice.

Snowflake hierarchies
Product: Product → Brand → Category → Department
Store: Store → City → State → Region
Key results
Additional tables: 6
Dimension storage saved: about 4.27 MB (39.7%)
Joins across three queries: 8 in the star schema and 18 in the snowflake schema
Recommendation

Keep the star schema. It needs fewer joins and is easier for business users, while the storage saved by snowflaking is small. Review the choice if a hierarchy grows, changes often or must be shared at a higher level.

Assumptions
Storage is estimated from assumed column sizes, without indexes or compression.
Each brand belongs to one category.
