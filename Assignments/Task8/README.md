TASK 8: QUERY PROCESSING PERFORMANCE

Name: K. Nikhil
Register No: 192525307
Course: CSA1613 - Data Warehousing and Data Mining
Slot: B

Aim
To compare query performance on normalised, star, indexed and summary designs.

Tools
PostgreSQL 16, Python, psycopg2, matplotlib and ReportLab.

Queries
1. Monthly net sales by department, 2026
2. Margin by state and category, Q3 2026
3. Net sales by customer segment in Chennai, June 2026

How to Run
Generate all four datasets using Task 7. Edit the PostgreSQL connection line in benchmark.py, then run:
python benchmark.py
Warning: use an empty test database, as the script drops and recreates the public schema.

Results at One Million Rows (Query 1, Query 2, Query 3)
Normalised: 695.71, 305.50, 12.65 ms
Star: 309.41, 127.50, 68.56 ms
Star with indexes: 268.33, 69.33, 8.67 ms
Star with summary: 1.30, 0.64, 0.48 ms

Findings
The star was faster than the normalised design for Queries 1 and 2. For Query 3, the normalised design was faster than the unindexed star because it had a date index. The summary table was fastest, but it must be refreshed after data loads and holds less detail.

Limitation
Tests used synthetic data and one user. Timings will differ on other computers.

Files
Task8_Performance.pdf
Task7_Task8_code.zip
