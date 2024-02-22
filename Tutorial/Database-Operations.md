# Preface
Databases are indispensable in website development. They are one of the main sources from which data is retrieved to show on the web page. However, the process of interacting with them are not always pleasant. Although many third-party libraries exist in C++ attempting to facilitate the flow, these libraries may involve complicated exception handling to properly handle potential errors. Besides, for relational databases specifically, the SQL statements used for database queries become hard to write as the table structure starts to be complicated, and error checking turns out to be harder too as they are seen as plain text by the program. Flero++ aims to address these problems by automating database connection and enabling declarative SQL statement construction.

# Database Connection
In Flero++, a database connection is done automatically. All you have to do is to tell the framework to which database it should connect. To specify database connection info, put a JSON object of the following format in your configuration file:
```javascript
{
  // ... other configurations
  "database": {
    "driver": "mysql",
    "host": "lovelyHost",
    "port": "1234",
    "dbname": "lovelyDB",
    "username": "User",
    "password": "MySecretPassword"
  }
  // ... other configurations
}
```
The following explains what each of the fields means:

 | Field | Description | Default Value (Used when the field is not found in the configuration)
| ------ | ------ | ------ |
| driver | The database driver used for database operations. This should be provided to the web developer  | (No Default Value) |
| host | Database host name | localhost |
| port | Database port | 3306 |
| dbname | Name of the database to conect to | (No Default Value) | 
| username | Database username | (No Default Value) |
| password | Database password | (No Default Value) |

After setting up the configuration, Flero++ will automatically connect to the database upon starting up the FPM.

# Database Queries with SQL Builder
After connecting to the database, it is time to run database queries. Flero++ supports all CRUD operations on a given database. All these abilities are delivered through the SQL Builder.

Instead of writing SQL statements as plain text, Flero++ supports constructing the SQL statement in a declarative way. This is achieved by using the SQL Builder.

## SELECT Queries
To make a SELECT query to the database, we need to obtain an object of class `SelectModel` under the namespace `SQLBuilder`:

```cpp
#include <fleropp/SQLBuilder.h>

SQLBuilder::SelectModel s;
```
After getting the object, you can run the database query as follows:
```cpp
#include <fleropp/SQLBuilder.h>

#include <vector>
#include <unordered_map>
#include <string>

SQLBuilder::SelectModel s;

std::vector<std::unordered_map<std::string, std::string>> result = 
s.select("name", "age")
 .from("user_info")
 .run();
// Get the name and age from the table "user_info"
```
As you can see, Flero++ will return the queried data of type `std::vector<std::unordered_map<std::string, std::string>>`. Each `std::unordered_map` represents one row, with each key being the name of each column and the value being the value of the specified column for that row, and all row data are put into the `std::vector`.

### Where clauses
Besides that, you can also create where clauses as you would do in a SQL statement:
```cpp
auto r = s.select("name", "age")
.from("user_info")
.where("id", ">", "10")
.run();
// Get name and age in the user_info table for all records with id greater than 10
```
You can also have complex where clause conditions with `Column` object:
```cpp
auto r = s.select("name", "age")
.from("user_info")
.where(column("id", ">", "10") && column("age", ">", "18"))
.run();
// Get name and age in the user_info whose id is greater than 10 as well as age greater than 18
```
You can see that the operator `&&` is used here to indicate logical AND. This is because `column` class has overloaded the `&&` operator. In fact, the `column` class has overloaded most logical operators (`&&`, `||` but NOT `!`) as well as comparison operators (`==`, `!=`, `>=`, `<=`, `>`, `<`). The return value of the overloaded operators is a reference to the `column` object for the corresponding composite condition.

### Getting SQL Statement String
Although there is no need to get a SQL statement in string in order to do database operations, Flero++ still makes it possible with a single call. After creating the SQL statement, you can always call the `str()` method to get the corresponding SQL statement as a string. 

**Note: This string is meant to be used by Flero++ when preparing the SQL statement so you will find that the actual values are replaced with a "?"
Eg. a `.where("id", ">", "10")` will be represented as `WHERE id > ?` in the string, where the actual value (10 in this case) will be replaced by the database backend when preparing the SQL statement**

All operations listed below share the same syntax as SELECT for the where clauses and getting the SQL statement as a string. Therefore, only basic examples and differences from the SELECT operation will be covered for the following operations.

## INSERT queries
To insert a record into the database, a `InsertModel` object is needed. Here is an example:
```cpp
InsertModel i;

auto n = i.into("user_info")
.insert("name", "Alice")
.insert("age", "18")
.run();
// Insert a record with name being Alice and age being 10 into the table "user_info"
```
Be aware that the return value of the `run()` method on an `InsertModel` object is the number of rows that got successfully inserted into the database.

## UPDATE queries
To update records in the database, a `UpdateModel` object is needed. Here is an example:
```cpp
UpdateModel u;

auto n = u.update("user_info")
.set("age", "19")
.where("name" , "=", "Alice")
.run();
// Update the age for the record whose name is "Alice" in the table "user_info"
```
Be aware that the return value of the `run()` method on an `UpdateModel` object is the number of rows that got successfully updated in the database.

You can update 

## DELETE queries
To delete records from the database, a `DeleteModel` object is needed. Here is an example:
```cpp
DeleteModel d;

auto n = d.from("user_info")
.where("name" , "=", "Alice")
.run();
// Delete the record whose name is "Alice" in the table "user_info"
```
Be aware that the return value of the `run()` method on an `DeleteModel` object is the number of rows that got successfully deleted from the database.

You can also delete **ALL** records from a table without a where clause:
```cpp
DeleteModel d;

auto n = d.from("user_info")
.run();
// Delete all records from the table "user_info"
```

# Database Driver
Flero++ has a built-in database driver implementation for mysql. You can extend the framework to support any relational database by implementing your own database driver.
To start, simply implement a class that inherits from `IDatabaseDriver` defined in `IDatabaseDriver.hpp` and override the following methods:
```cpp
size_t create_entry_impl(const std::string& query, const std::vector<std::string>& bindings);
std::vector<std::unordered_map<std::string, std::string>> read_entry_impl(const std::string& query, const std::vector<std::string>& bindings);
size_t update_entry_impl(const std::string& query, const std::vector<std::string>& bindings);
size_t delete_entry_impl(const std::string& query, const std::vector<std::string>& bindings); 
```
All methods take the same type of parameters: The `query` parameter will be the SQL statement ready for preparation (i.e. with the actual values being `?`) and the `bindings` parameter will be a `std::vector<std::string>` that contains all bindings from SQLBuilder models (`SelectModel`, `InsertModel`, `UpdateModel` and `DeleteModel`) in string. The order of the binding values in the given vector is guaranteed to be the same as the order in which the `?` placeholders appear in the query.

Below are the explanation of the intended function of each method:

`create_entry_impl` will be called when users are trying to insert a record into the database table. This method should return the number of rows successfully inserted into the database table.

`read_entry_impl` will be called when users are trying to get records from the database table. This method should return a `std::vector<std::unordered_map<std::string, std::string>>`. Each `std::unordered_map` should represent one row of queried data and the key of each entry in the `std::unordered_map` should be a column name of that row and the value being the corresponding data in that column.

`update_entry_impl` will be called when users are trying to update records in the database table. This method should return the number of rows successfully updated in the database table.

`delete_entry_impl` will be called when users are trying to delete records from the database table. This method should return the number of rows successfully deleted from the database table.

Besides, the database driver class must have a constructor like the following:
```cpp
public CLASSNAME(const std::string& username, const std::string& password,
        const std::string& db, const std::string& host, const std::string& port);
```
The `username` parameter is the username of the database to which Flero++ is trying to connect;

The `password` parameter is the password for the username to connect to the database;

The `db` parameter is the name of the database to which Flero++ is trying to connect;

The `host` parameter is the host name of the database server;

The `port` parameter is the port to which the database server is listening.

Please make sure to properly initialize the database driver object as the above information denoted by the constructor parameters will not be provided for any database operations after the connection to the database is established.

Finally, call the following macro after your class definition so that the framework will load your database driver correctly:
```cpp
INIT_DB_DRIVER(CLASSNAME);
```
This macro is also defined in `IDatabaseDriver.hpp`