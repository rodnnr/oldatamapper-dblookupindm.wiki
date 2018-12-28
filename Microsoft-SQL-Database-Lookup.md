## Prerequisites for Microsoft SQL
The first part of this guide aims to provide the steps that are required to retrieve data from a remote Microsoft SQL Server using the “Action” step in the Data Mapper
Prerequisites for Microsoft SQL
To ensure a successful connection to Microsoft SQL Server, the below configuration should be made on the machine running your SQL Server instance:

1.	You need to enable mixed mode security when you install Microsoft SQL Server so that you can connect using a user name and password.
2.	The JDBC driver only works with the TCP/IP protocol which is disabled by default on SQL Express. You need to enable the TCP/IP Protocol from the SQL Server Configuration Manager that ships with SQL Express and re-start the SQL Server service. Look under SQL Server Network Configuration ->Protocols for SQLEXPRESS-> TCP/IP->Enable.
3.	Set the TCP Port by right-clicking on “TCP/IP”, then click on “Properties” and clicking on the “IP Addresses” tab. The Default port is 1433.
![TCP Port](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/1.png)

4.	Restart the SQL Server Service to apply the changes.
5.	Add TCIP Port 1433 and UDP Port 1434 in your firewall Inbound Rules
![Add TCP 1433 and UDP 1434 to firewall inbound rules](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/2.png)
6.	Allow remote connection to the SQL Server. Log into your Microsoft SQL Server instance from SQL Server Management Studio. Right click the server and click on Properties.

    ![SQL Server properties](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/3.png)

Navigate to Connections and ensure that Allow remote connections to this server is checked. 
       ![Allow remote connections](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/4.png)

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

# Application in Connect Data Mapper

In this example, we have a CSV data file of customers’ orders, which does not include the actual customers name and contact details. Instead, this information resides on a remote Microsoft SQL Database table. This example will demonstrate how the companyName and contactName fields can be retrieved from the [dbo].[Customers] table of the [Northwind] database.

The first step is to load the CSV in the Data Mapper, then Add Extract Step to perform a standard:
![CustomerID](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/5.png) 

Now that the order details have been extracted, we can use the customerID field common between the CSV data file and the [dbo].[Customers] table in a SQL SELECT statement to then retrieve the corresponding customer’s details such as companyName and contactName.
![SQL](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/6.png)

For instance, in Microsoft SQL Management Studio, we would normally run the below SELECT statement to retrieve the _CompanyName_ and _ContactName_ of the order where the _CustomerID_ is _‘HANAR’_:
```sql
SELECT CustomerID, CompanyName, ContactName FROM [Northwind].[dbo].[Customers]
WHERE	CustomerID = 'HANAR'
```
![SQL Query](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/7.png)
We can execute the same command in the Data Mapper with the following steps:
After the above Extract step, Add Action step to open a connection to the SQL database, then query relevant table and save the result of the query in the resultSet with the following script:

```javascript
let connectionURL = "jdbc:sqlserver://;serverName=localhost\\OLSupport;integratedSecurity=true;databaseName=Northwind";
//let connectionURL = //"jdbc:sqlserver://;serverName=localhost\\OLSupport;integratedSecurity=false;databaseName=Northwind";

var custID = data.extract('CustomerID',0).trim();

if(custID){
  let sqlConnection = db.connect(connectionURL, "", ""); //integratedSecurity=true
  //let sqlConnection = db.connect(connectionURL, "sqlUser", "sqlPassword"); //integratedSecurity=false

  let sqlQuery = "SELECT [CompanyName],[ContactName] FROM [dbo].[Customers] where CustomerID=" + "'" + custID + "'";

  resultSet = sqlConnection.createStatement().executeQuery(sqlQuery);
  resultSet.next();
}
```
![ConnectionURL](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/8.png)

Once we have a _resultSet_, we can now extract the relevant _CompanyName_ and _ContactName_ from it. It can be necessary to make sure the resultSet is not empty. After **resultSet.next()**, check the current row with **getRow()**. If it returns 0, then no data was included in the resultSet. If _getRow()>=1_, then you have at least one row.

To do this, simply add an _Extract_ Step. A new field named Field is automatically added in the Data Model. To rename the field, click on the Order and Rename icon in the Field Definition window under the Extract Step properties.

Make sure the Field Definition Mode is set to JavaScript and insert the following JavaScript Ternary expression to extract the _CompanyName_:
```javascript
let companyName;
companyName = resultSet.getRow() ? resultSet.getString("companyName") : "";
```
To extract the _ContactName,_ right-click on the above _Extract_ step, select _“Add a Step”_ and then select _“Add Extract Field”_. Rename the field, set its _Definition Mode_ to JavaScript and insert the following expression:
```javascript
let contactName;
contactName = resultSet.getRow() ? resultSet.getString("ContactName") : "";
```
Note: In case where the _ResultSet_ is empty, instead of returning the empty string, you may choose to output a default value or run another expression.
![Extract](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/9.png)

Finally close the ResultSet and the SQL connection as well:
```javascript
resultSet.close();
sqlConnection.close();
```
![close connection](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/10.png)

[Back to top](Microsoft-SQL-Database-Lookup#Prerequisites-for-Microsoft-SQL)