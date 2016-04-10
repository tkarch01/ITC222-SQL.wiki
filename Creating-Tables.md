# Creating Tables

## Add the following tables to metroAlt with the following columns and constraints

1. BusService  
  BusServiceKey int identity primary key  
  BusServiceName variable character, required  
  BusServiceDescription variable character  

1. Maintenance  
  MaintenanceKey int, an identity, primary key   
  MainenanceDate Date, required   
  Buskey int foreign key related to Bus, required 
  
1. MaintenanceDetail (we will use Alter table statements to add Keys to this table)   
  MaintenanceDetailKey int identity    
  Maintenancekey int  required   
  EmployeeKey int  required   
  BusServiceKey int  required   
  MaintenanceNotes  variable character   
 
1.  Use alter table to add a primary key constraint to Maintenance detail setting MaintenanceDetailKey as the primary key

1.  Use alter table to set MaintenceKey as a foreign key

1.  Use alter table to set EmployeeKey as a foreign key

1.  Use alter table to set BusServiceKey as a foreign key

1.  Add a column to BusType named BusTypeAccessible. Its data type should be bit 0 for no and 1 for yes.

1.  Use alter table to Add a constraint to email in the Employee table to make sure each email is unique
