### Info
This page is where I document how I plan to build my database to analyze the gender pay gap. Here, I plan to detail my ideas for creating tables, editing the data before importing, importing the data, and checking for errors after importing. These ideas will be written down in both pseudocode and paragraph form.

### Designing the Databasehttps://github.com/mattkimtx/gender_pay_gap/wiki/_new

1. First, I am planning to edit my data beforehand on google sheets to quickly scan the data and make sure there are not any cells that are unfilled and make everything lowercase for easier querying. I will also try to organize the columns by gender to try and count how many cells are male and female.

2. I will then import my data by using the table import wizard and then perform a few quick select statements listed below.

> - Select all of the rows
- > count the number of rows (compare to google sheet)
> - Check for duplicates

> - Select all attributes with null values
> - identify which employee id has null values and evaluate

> - Select all male employees and count
> - Select all female employees and count

3. Now that I have imported the data into a table, I will now use select statements to insert the data into the ERD diagram I have created.
- > Select job name, department name, gender, and age
> - insert into Employee table

> - Select Education, Performance Score, and Seniority
> - Insert into the Qualities table
> - If duplicate do not add

> - Select base pay, bonus
> - Insert into the Salary table

> - Use the first imported table to match Quality IDs and Salary IDs to the Employee table.

> - Select all
> - make sure no ID field is left Null.