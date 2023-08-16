# Rundown: Implementing the Schema

### View my SQL script for the schema here! -> [CLICK ME](https://github.com/mattkimtx/gender_pay_gap/blob/main/Implementing%20Schema/schema_implementation.sql)
> This script is not the initial script that I submitted for my assignment because I soon realized that I had made an error with the syntax. I did not specify that the primary keys should automatically increment.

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