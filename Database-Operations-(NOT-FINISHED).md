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
