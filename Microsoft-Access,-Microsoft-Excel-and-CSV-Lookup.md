## Prerequisites

Since OL Connect is a 64-bit application, we will need the following two prerequisites
*	Microsoft Access Database Engine 2010 for 64-bit Windows
*	64-bit DSN

### Microsoft Access Database Engine 2010 for 64-bit Windows

Download and install Microsoft Access Database Engine 2010 for 64-bit Windows from the following link:
http://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=13255

Note that launching the installation of a Microsoft Access Database Engine in the usual way, on a machine with an Office installation architecture different from the current one (e.g. 32-bit on 64-bit), may cause the installation to fail. 

![Failed Install of Access Database engine](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/12.png)

To have it run properly, you need to launch it from a command line with the “/passive” argument specified:
![install with passive mode](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/13.png)

### Create 64-bit Data Source Names (DSN)
To create a 64-bit System DSN:

*	Open the Windows Control Panel and navigate to Administrative Tools > ODBC Data Source(64-bit)
*	Click on the “System DSN” tan and click on Add
*	Select the driver that corresponds to your file type 
	* For Access files, select Microsoft Access Driver (*.mdb, *.accdb)
	* For CSV files, select Microsoft Text Driver (*.txt, *.csv)
	* For Excel files, select Microsoft Excel Driver (*.xls, *.xlsx, *.xlsm, *.xlsb)
*	Click Finish to select your Access, CSV or Excel file
*	Give your DSN a name. We will call it “SalesRep” for this example
 ![DSNs](https://github.com/rodnnr/oldatamapper-dblookupindm/blob/master/assets/14.png)

## Building JDBC-ODBC Connection URL
The JDBC-ODBC Bridge allows Java applications to use the JDBC API with many existing ODBC drivers.
The general form of the connection URL for Access, Excel and CSV files is:
```javascript
"jdbc:odbc:DSN_Name"
```
 
where:  _DSN_Name_ is the ODB Data Source Name;
Hence, to connect to either of the above database, we can use the following code:
```javascript
//To connect to a Excel database
let connectionURL = "jdbc:odbc:SalesRepsExcel";
let excelConnection = db.connect(connectionURL,"","");

/* To connect to CSV database
let connectionURL = "jdbc:odbc:SalesRepsCSV";
let csvConnection = db.connect(connectionURL,"","");
*/

/* To connect to Access database
let connectionURL = "jdbc:odbc:SalesRepsAccess";
let accessConnection = db.connect(connectionURL,"","");
*/
```
 
## Querying a Microsoft Access Database
Once we have a JDBC connection object, we can then use it to create statements and execute queries, which will return a result set. For a Microsoft Access database, the code is as follow
```javascript
let connectionURL = "jdbc:odbc:SalesRepsAccess";
let repID = record.fields.RepID;

if(repID){
   let accessConnection = db.connect(connectionURL,"","");
   let accessQuery = "SELECT * FROM SalesReps WHERE RepID=" + "'" + repID + "'";
   resultSet = accessConnection.createStatement().executeQuery(accessQuery);
   resultSet.next();
```
 

## Querying a Microsoft Excel Database
Querying a Microsoft Excel database is similar with the procedure for Access, the only difference here is that is that Microsoft Excel Sheet name you are querying from must be followed by the $ sign and enclosed in square brackets:
```javascript
let connectionURL = "jdbc:odbc:SalesRepsExcel";
let repID = record.fields.RepID;

if(repID){
   let excelConnection = db.connect(connectionURL,"","");
   let excelQuery = "SELECT * FROM [SalesReps$] WHERE RepID=" + "'" + repID + "'";
   resultSet = excelConnection.createStatement().executeQuery(excelQuery);
   resultSet.next();
}
```
 

## Querying a CSV file
The code for querying a CSV file is similar with the only difference that the table name to query from is the actual CSV file name and must be enclosed in double quotes:
```javascript
let connectionURL = "jdbc:odbc:SalesRepsCSV";
let repID = record.fields.RepID;

if(repID){
   let csvConnection = db.connect(connectionURL,"","");
   let csvQuery = "SELECT * FROM \"SalesReps.csv\" WHERE RepID=" + "'" + repID + "'";
   resultSet = csvConnection.createStatement().executeQuery(csvQuery);
   resultSet.next();
}
```
 

## Retrieving data from a Result Set
The above query return a result set object. We can then use the methods of the _ResultSet_ object, such as _getString()_, to retrieve the desired data.

For example, use the following code in an_ Extract_ step to retrieve the value of the current Rep’s Email from the Access, Excel or CSV database and assign to a field in the Data Mapper:
```javascript
let repEmail;
repEmail = resultSet.getRow() ? resultSet.getString("Email") : "";
``` 

## Closing JDBC Connections
It is good practice to explicitly close all connections to the database to end each database session rather than leaving the task to the Java’s garbage collection.
To close the above opened connection, you should call close() method as follows:
```javascript
resultSet.close();
accessConnection.close();
//excelConnection.close();
//csvConnection.close();
```
Reference JDBC Basics
https://docs.oracle.com/javase/tutorial/jdbc/basics/

[Back to top](Microsoft-Access,-Microsoft-Excel-and-CSV-Lookup#Prerequisites)
