Subqueries
 Submit Assignment
Due Apr 22 by 11:59pm  Points 10  Submitting a text entry box, a media recording, or a file upload
This involves joining tables, then using a subquery. Return the employee key, last name and first name, position name and hourly rate for those employees receiving the maximum pay rate.
Use only subqueries to do this. Return the key, last name and first name of every employee who has the position name “manager.”
This is very difficult. It combines regular aggregate functions, a scalar function, a cast, subqueries and a join. But it produces a useful result. The results should look like this: User Ridership totals for the numbers.
aggregatefunctions.png

The Total  is the grand total for all the years. The Percent is Annual Total / Grand Total * 100
Create a new table called EmployeeLite. It should have the following structure:
EmployeeZ
EmployeeKey int,
EmployeeLastName nvarchar(255),
EmployeeFirstName nvarchar(255),
EmployeeEmail Nvarchar(255)

Use an insert with a subquery to copy all the employees from the employee table whose last name starts with “Z.”
This is a correlated subquery. Return the position key, the employee key and the hourly pay rate for those employees who are receiving the highest pay in their positions. Order it by position key.