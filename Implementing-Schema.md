# General Information About Page:
This page is to document my process of implementing the schema that I created in the previous assignment, Milestone 2. On this page, I am including the SQL script for my schema, a picture of my schemas, and any related insights such as troubleshooting. This script is not the initial script that I submitted for my assignment because I have documented the errors in the analysis and troubleshooting section at the bottom of this page. Please feel free to reach out to me at matthewkimtx@gmail.com for any questions or comments about this page.

### Pseudocode for the script:

* `Create tables Salary, Qualities, and Employee`
* `Add primary keys and attributes to Salary and Qualities`
* `Add primary keys, foreign keys, and attributes to Employee`
* `Select all from each table to check for the correctness of each table`

_View my SQL script for the schema here! -> [CLICK ME](https://github.com/mattkimtx/gender_pay_gap/blob/main/Implementing%20Schema/schema_implementation.sql)_

### Here are pictures of my implemented schema through MySQLWorkbench.

> ![](https://github.com/mattkimtx/gender_pay_gap/blob/main/Implementing%20Schema/Schema_toolbar_left.png)
> 
> _Screenshot of the tables from the left side toolbar_

### Structure of the Database
I am using a relational database to store the data where I have created three tables: Salary, Qualities, and Employee. The Employee table is related to the Salary and Qualities table through two foreign keys, sl_id and ql_id (both integer variables), which are the primary keys of the Salary and Qualities table respectively.

Some benefits of using a relational database include simpler models, easier queries, the ability to reduce data duplication, and normalization. These are all valuable traits that I will take advantage of when developing this database. If I choose to expand my database or ask complex questions, they can all be done with simple commands that will make analyzing the gender pay gap easier and more accurate.

However, there are some drawbacks to using relational databases which include the difficulty to maintain larger databases, the cost of storing lots of data that is not optimized for storage, and the difficulty of representing very complex relationships with only tables. These are valid concerns if I was perhaps performing an analysis on the US census data that represents hundreds of millions of people and having to store all of it in different tables. Luckily for me, I am only storing a dataset that includes only 9 columns with 200 rows, and due to the small size, I will not encounter the limitations of relational databases.


### Analysis and Troubleshooting
- When first creating my schema, I had forgotten to include 'auto_increment' for my primary keys. Therefore, when I created my first insert statement, it threw an error saying that it requires a (primary key).
- 