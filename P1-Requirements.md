# Store App 2.0
### Into the Web

## Overview:
Creating a Rest API using ASP.NET framework and deploying it as a web service using DevOps. Every change you make on your remote repo will automatically build, test, and deploy your app into a web service. Certain functionalities are changed so make sure you check everything listed.

## Functionality:
* Add a new customer
* Search for a customer
* Verify customer/manager credentials
   * With username and password (They don't need to be encrypted and can be stored only in the database)
   * If you want a challenge, you can use ASP.NET identity (the official libraries used to manage user credentials 
   and store it in a very secure manner)
   * Another way is using libraries in C# that will encrypt a password into some hash value based on some key you 
   defined and only you have access to and also decrypt it that way
* Display details of an order for a customer (not required for a store)
  * I do mean details, not just the IDs
  * It should list the items they brought and how much they cost based on the quantity they brought (Ex: 10 Pencil = 10*$2.99 = $29.9)
  * It should list what store they ordered from
  * It should show the total costs of all the products combined
* Place orders to store locations for customers
  * Be able to purchase multiple items with one order
* View order history of customer
  * Must be able to sort it via the date it was created and the total cost
  * Might be useful to look into DateTime datatype in C# and in SQL
* View order history of location
  * Must be able to sort it via the date it was created and the total cost
* View location inventory
* The customer should be able to purchase multiple products
  * Make sure validation is set so you cannot buy more than the quantity listed in the store's inventory
* The manager should be able to replenish inventory
  * Manager is a separate entity from a customer

## Additional requirements:
* Exception Handling
* Input validation
* Logging (useful ones)
* At least 20 unit tests w/ 50% or above code coverage (BL must be tested as well)
* Use Moq for testing
* Data should be persisted, (no data should be hard coded)
* You should use PostgreSQL DB
  * This is debatable at the moment, for now do it on SQL Server
* WebApp should be deployed using Azure App Services
* A CI/CD pipeline should be established using Github actions
* DB structure should be 3NF
* Should have an ER Diagram
* Code should have xml documentation

Tech Stack:
* C#
* PostgreSQL DB (maybe)
* ADO.NET
* Xunit
* Moq
* Serilog or Nlog
* Azure 
* Azure DevOps
* ASP.NET webapi
