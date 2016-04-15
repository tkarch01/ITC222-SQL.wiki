Creating and Altering objects
 Submit Assignment
Due May 19 by 11:59pm  Points 10  Submitting a text entry box, a media recording, or a file upload
Create a temp table to show how many stops each route has. the table should have fields for the route number and the number of stops. Insert into it from BusRouteStops and then select from the temp table.
Do the same but using a global temp table.
Create a function to create an employee email address. Every employee Email follows the pattern of "firstName.lastName@metroalt.com"
Create a function to determine a two week pay check of an individual employee.
Create a function to determine a hourly rate for a new employee. Take difference between top and bottom pay for the new employees position (say driver) and then subtract the difference from the maximum pay. (and yes this is very arbitrary).
Create a stored procedure to enter a new employee, position and pay rate which uses the functions to create an email address and the one to determine initial pay. Use the stored procedure to add a new employee.
Create a stored procedure that allows an employee to edit their own information name, address, city, zip, not email etc.  The employee key should be one of its parameters. Use the procedure to alter one of the employees information
Create a trigger to fire when an employee is assigned to a second shift in a day. Have it write to an overtime table. the Trigger should create the overtime table if it doesn't exist. Add an employee for two shifts to test the trigger.