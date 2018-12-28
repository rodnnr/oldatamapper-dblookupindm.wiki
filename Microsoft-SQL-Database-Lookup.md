# Microsoft SQL Database Lookup

## Prerequisites for Microsoft SQL
The first part of this guide aims to provide the steps that are required to retrieve data from a remote Microsoft SQL Server using the “Action” step in the Data Mapper
Prerequisites for Microsoft SQL
To ensure a successful connection to Microsoft SQL Server, the below configuration should be made on the machine running your SQL Server instance:

1.	You need to enable mixed mode security when you install Microsoft SQL Server so that you can connect using a user name and password.
2.	The JDBC driver only works with the TCP/IP protocol which is disabled by default on SQL Express. You need to enable the TCP/IP Protocol from the SQL Server Configuration Manager that ships with SQL Express and re-start the SQL Server service. Look under SQL Server Network Configuration ->Protocols for SQLEXPRESS-> TCP/IP->Enable.
3.	Set the TCP Port by right-clicking on “TCP/IP”, then click on “Properties” and clicking on the “IP Addresses” tab. The Default port is 1433.
4.	Restart the SQL Server Service to apply the changes.
5.	Add TCIP Port 1433 and UDP Port 1434 in your firewall Inbound Rules
6.	Allow remote connection to the SQL Server. Log into your Microsoft SQL Server instance from SQL Server Management Studio. Right click the server and click on Properties.Navigate to Connections and ensure that Allow remote connections to this server is checked.   

## Processing SQL Statements with JDBC

In this example, we are supplied with a CSV data file, which contains information about customers’ orders’ details such as the OrderID, CustomerID and Shipping Address and dates details; but what is missing from the CSV data file is the actual customer’s name (CompanyName) and a contact name (ContactName). This information available in the Customers Table of the Northwind database, which resides on a Microsoft SQL Server.

In general, to process any SQL statement with JDBC, you follow these steps:
*	Establish a connection to the database on the SQL Server.
*	Create a statement.
*	Execute the query.
*	Process the ResultSet object.
*	Close the connection.
   
**Example:** The below script establishes a connection to the Northwind database on a local SQL Server, queries the [Customers] table using the CustomerID field taken from the CSV data file. 

```javascript
let connectionURL = "jdbc:sqlserver://localhost\\SQLEXPRESS:1433;integratedSecurity=false;databaseName=Northwind";
let custID = data.extract('CustomerID',0).trim();

if(custID){
  let sqlConnection = db.connect(connectionURL, "username", "password");
  let sqlQuery = "SELECT [CompanyName],[ContactName] FROM [dbo].[Customers] where CustomerID=" + "'" + custID + "'";

  resultSet = sqlConnection.createStatement().executeQuery(sqlQuery);
  resultSet.next();

  resultSet.close();
  sqlConnection.close();
}
```

 The documentation on how to build the Connection URL is available on the [MSDN website](https://docs.microsoft.com/en-us/sql/connect/jdbc/building-the-connection-url)

