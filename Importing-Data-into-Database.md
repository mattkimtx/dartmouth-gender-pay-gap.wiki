# General Information About this Page
I am focusing on how I imported the data from the gender pay gap .csv file into my SQL database. This page will answer what method I used to import the database, how I handled troubleshooting, the limitations of my import methods, any security or privacy concerns, and how I will manage to maintain this database throughout the rest of this project.

### Importing Data: Methods and Thoughts Processes
**PART 1**: Preparing Data
- I prepared my data by visually scrolling through the data in an Excel sheet, and I performed in that Excel sheet a search to find any empty cells. Luckily, this dataset is both short and had no duplicates which made it very easy for me to import in the next step.

**PART 2**: Importing to MySQLWorkbench
- I took the .csv file that I prepared in Excel, and I imported it into MySQLWorkbench using the _table data import wizard_. This step was very straightforward, and the database had no errors in importing. However, the name of the table became a bit strange (gender_pay_gap.`glassdoor gender pay gap`) because the table name is a string with no underscores. Therefore, the database requires a longer title for the table in order to know which table I am referencing. This has made the syntax for calling this table a bit hard to read, but it is manageable.

**PART 3**: Decomposing Data
- In order to break my table _gender_pay_gap.`glassdoor gender pay gap`_ down into the ERD that I created in milestone 2, I used 3 different queries to populate the tables Salary, Qualities, and Employee.

Here is my insert statement for the Salary table.
![](https://github.com/mattkimtx/gender_pay_gap/blob/main/Importing_Database/Picture_Employee_Insert.png)

Here is my insert statement for the Qualities table.
![](https://github.com/mattkimtx/gender_pay_gap/blob/main/Importing_Database/Qualities_Insert.png)

Lastly, here is my insert statement for the Employee table.
![Lastly, here is my insert statement for the Employee table](https://github.com/mattkimtx/gender_pay_gap/blob/main/Importing_Database/Salary_Insert.png)

**PART 4**: Cleaning Up Data
 text

### Handling Troubleshooting

### Limitations of Design and Implementation

### Security and Privacy Concerns

### Plans for Maintaining the Database