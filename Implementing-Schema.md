# Rundown: Implementing the Schema

### View my SQL script implementing the schema here! -> [CLICK ME](https://github.com/mattkimtx/gender_pay_gap/blob/main/Implementing%20Schema/schema_implementation.sql)

### Here are pictures of my implemented schema through MySQLWorkbench.

> ![](https://github.com/mattkimtx/gender_pay_gap/blob/main/Implementing%20Schema/Schema_toolbar_left.png)
> 
> _Screenshot of the tables from the left side toolbar_

### Analysis and Troubleshooting
- When first creating my schema, I had forgotten to include 'auto_increment' for my primary keys. Therefore, when I created my first insert statement, it threw an error saying that it requires a (primary key).