# Rundown: Implementing the Schema

_View my SQL script for the schema here! -> [CLICK ME](https://github.com/mattkimtx/gender_pay_gap/blob/main/Implementing%20Schema/schema_implementation.sql)_

### General Information About Page:
This page is to document my process of implementing the schema that I created in the previous assignment, Milestone 2. On this page, I am including the SQL script for my schema, a picture of my schemas, and any related insights such as troubleshooting. This script is not the initial script that I submitted for my assignment because I have documented the errors in the analysis and troubleshooting section at the bottom of this page. Please feel free to reach out to me at matthewkimtx@gmail.com for any questions or comments about this page.

### Pseudocode for the script:

* `Create tables Salary, Qualities, and Employee`
* `Add primary keys and attributes to Salary and Qualities`
* `Add primary keys, foreign keys, and attributes to Employee`
* `Select all from each table to check for the correctness of each table`

### Here are pictures of my implemented schema through MySQLWorkbench.

> ![](https://github.com/mattkimtx/gender_pay_gap/blob/main/Implementing%20Schema/Schema_toolbar_left.png)
> 
> _Screenshot of the tables from the left side toolbar_

### Analysis and Troubleshooting
- When first creating my schema, I had forgotten to include 'auto_increment' for my primary keys. Therefore, when I created my first insert statement, it threw an error saying that it requires a (primary key).