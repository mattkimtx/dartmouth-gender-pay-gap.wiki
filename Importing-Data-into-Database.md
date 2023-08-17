# General Information About this Page
I am focusing on how I imported the data from the gender pay gap .csv file into my SQL database. This page will answer what method I used to import the database, how I handled troubleshooting, the limitations of my import methods, any security or privacy concerns, and how I will manage to maintain this database throughout the rest of this project.

### Importing Data: Methods and Thoughts Processes
**PART 1**: Preparing Data
- I prepared my data by visually scrolling through the data in an Excel sheet, and I performed in that Excel sheet a search to find any empty cells. Luckily, this dataset is both short and had no duplicates which made it very easy for me to import in the next step.

**PART 2**: Importing to MySQLWorkbench
- I took the .csv file that I prepared in Excel, and I imported it into MySQLWorkbench using the _table data import wizard_. This step was very straightforward, and the database had no errors in importing. However, the name of the table became a bit strange (gender_pay_gap.`glassdoor gender pay gap`) because the table name is a string with no underscores. Therefore, the database requires a longer title for the table in order to know which table I am referencing. This has made the syntax for calling this table a bit hard to read, but it is manageable.

**PART 3**: Decomposing Data
- In order to break my table _gender_pay_gap.`glassdoor gender pay gap`_ down into the ERD that I created in milestone 2, I used 3 different queries to populate the tables Salary, Qualities, and Employee.

***
Here is my insert statement for the Salary table.
![](https://github.com/mattkimtx/gender_pay_gap/blob/main/Importing_Database/Picture_Employee_Insert.png)
***
Here is my insert statement for the Qualities table.
![](https://github.com/mattkimtx/gender_pay_gap/blob/main/Importing_Database/Qualities_Insert.png)
***
Lastly, here is my insert statement for the Employee table.
![](https://github.com/mattkimtx/gender_pay_gap/blob/main/Importing_Database/Salary_Insert.png)
***

**PART 4**: Cleaning Up Data
- For the most part, this schema had no errors, and I did not find any duplicates within the set. All of the job titles were in the same format and the salaries were in the same format. For the next milestone, I will try to redo the ERD because I realized that the current ERD is not normalized properly, and I could have split up the job titles into two components. Most of the job titles have (word)(engineer), and I could perhaps make the database more specific by grouping the engineers together with one type of ID.

### Handling Troubleshooting
- Troubleshooting for this step was very simple. I had a few errors with my querying not having the right syntax, but after thinking about what specifically I am querying and referencing past class lab queries, I was able to solve them without creating redundancy.

### Limitations of Design and Implementation
- In general, I feel my database design and implementation were not enough because I realized my database was not normalized properly, resulting in both the Employee ID (ep_id) and the Salary ID (sl_id) being the same in the Employee table. There are now multiple primary keys, and my database does not satisfy the third normal form, which I would like to achieve.

### Security and Privacy Concerns
- I plan to add a feature allowing one to insert more information into this table and perform queries through a server like AWS, and I think that I may restructure my database to make it hard to query and get everything from the table. I may also research ways to encrypt my data, so even if somebody successfully performs a SQL injection, they will have a hard time deciphering the information. 

- For privacy concerns, I do not include any personal information that may lead to identity theft such as name, address, SSN, credit card, and other legal documents. Since this database has columns that are ambiguous, I am confident that the real identities of each of these people will be kept relatively safe. The only possible way that someone can find these people is by doing a specific query with the exact amount of money each person makes because querying for both bonus pay and base pay does yield distinct results in my database.

### Plans for Maintaining the Database
- I plan to reorganize my database's ERD in order to achieve a third normal form, and when I plan to insert more data into the database, I will plan for adapting my database's ERD in case duplicates occur.