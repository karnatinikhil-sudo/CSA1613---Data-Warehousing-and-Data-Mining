TASK 5: OLAP OPERATIONS ON STUDENT FEE COLLECTION DATA

Name: K. Nikhil
Register No: 192525307
Course: CSA1613 - Data Warehousing and Data Mining

About
This task applies OLAP operations to the institution's fee collection data to compare departments, years and semesters.

Dataset
Departments: CSE, ECE and IT
Years: 2024 and 2025
Semesters: I and II
Measure: Fees collected (Rs. lakh)

Operations Performed
1. Roll-up: Semester collections were added to get yearly totals for each department.
2. Drill-down: The 2025 total was broken down by department and semester.
3. Slice: Only the records for 2025 were selected.
4. Dice: CSE and ECE records for Semester I of 2024 and 2025 were selected.
5. Pivot: Departments were shown as rows and years as columns.

Key Results
2024 total: Rs. 104 lakh
2025 total: Rs. 141 lakh
Grand total: Rs. 245 lakh
Dice total: Rs. 85 lakh
Increase from 2024 to 2025: Rs. 37 lakh (35.6%)

Department Totals
CSE: Rs. 110 lakh
ECE: Rs. 75 lakh
IT: Rs. 60 lakh

Conclusion
Fee collections increased in all three departments from 2024 to 2025. CSE recorded the highest collection over the two years.

File
Nikhil_192525307_CSA1613.pdf contains the SQL queries, results and interpretations.
