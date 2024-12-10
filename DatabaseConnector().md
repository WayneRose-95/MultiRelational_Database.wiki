A class which contains methods which allow for connections to databases, as well as uploading tables to databases. 

This class takes no parameters. It can be instantiated by assigning it to a variable. 

Example usage 

`````
database_connection = DatabaseConnector() 
`````
This class contains the following methods:

- read_database_credentials 
- create_connection_string 
- initialise_database_connection 
- upload_to_db 

# read_database_credentials
## Parameters 

`config_file` (yaml) : The file path to where the .yaml file is located. 

## Explanation 
Reads database credentials from a .yaml file. 
 
Returns a dictionary containing key-value pairs of the .yaml file. 

If the user does not pass in a .yaml file then, a ValueError will be raised. 

If the pathway to the file cannot be found then a FileNotFoundError will be raised. 

Else if the user passes in an invalid .yaml file then a YAMLError will be raised.  

## Example usage: 
Assuming that the user has a .yaml file named **test.yaml**
````
test.yaml file 

DATABASE_TYPE: 'postgresql'
DBAPI: 'psycopg2'
RDS_USER: 'my_user'
RDS_PASSWORD: password123
RDS_HOST: localhost
RDS_PORT: 5432
RDS_DATABASE: mydb

````

```
# Instantiate an instance of the class 

database_connection = DatabaseConnector() 

database_connection.read_database_credentials("test.yaml") 

```

Output 

````
{
  DATABASE_TYPE: 'postgresql', 
  DBAPI: 'psycopg2', 
  RDS_USER: 'my_user', 
  RDS_PASSWORD: password123, 
  RDS_HOST: localhost, 
  RDS_PORT: 5432, 
  RDS_DATABASE: mydb
}

````

# create_connection_string

## Parameters
- `config_file_name` : The file pathway to the config_file. 
- `connect_to_database` (bool) : A boolean flag which decides whether to connect to a specific database or not. By default, this is set to False. 
- `new_db_name` (None) : The name of the new database to connect to. By default, this is set to None


Creates a string based on the dictionary returned from the read_database_credentials method. 

This method calls the read_database_credentials method, and uses the dictionary returned from it to create a connection string, which opens connections to the database. 

If `connect_to_database` is False, then the connection string will only connect to the server where the database is hosted. 

If `connect_to_database` is True, then the connection string created will aim to connect to a database on the server.

In the case where `connect_to_database` is True, then the `new_db_name` parameter must be filled in. 

If new_db_name is not filled in, then a ValueError will be raised. 

## Example Usage 

### Creating a connection string to connect to a server 

```
database_connection = DatabaseConnector() 

database_connection.create_connection_string("test.yaml") 
 
```

Where test.yaml

```
DATABASE_TYPE: 'postgresql'
DBAPI: 'psycopg2'
RDS_USER: 'my_user'
RDS_PASSWORD: password123
RDS_HOST: localhost
RDS_PORT: 5432
RDS_DATABASE: mydb
```

Output 

```
"postgresql+psycopg2://my_user:password123}@localhost:5432"
```
### Creating a connection string to connect to a database

```
database_connection = DatabaseConnector() 

database_connection.create_connection_string("test.yaml", connect_to_database=True, new_db_name="mydb") 
 
```

Output 

```
"postgresql+psycopg2://my_user:***@localhost:5432/mydb"
```
 

# initialise_database_connection

## Parameters 

- `config_file_name` : the file pathway to the config_file. 
- `connect_to_database` (bool) : A boolean flag which decides whether to connect to a specific database or not. By default, this is set to False. 
- `new_db_name` (None) : The name of the new database to connect to. By default, this is set to None
- `isolation_level` = "AUTOCOMMIT"


## Explanation

This method is used to establish a connection to the database. 

This method uses the connection string created from the `create_connection_string` method. 

The method returns a database_engine which is created from sqlalchemy's create_engine function. 

If the connection is successful, the database_engine will be returned, and the user will be shown a message stating the connection was successful. 

If the database connection is unsuccessful, an OperationalError will be raised. 

By default, the isolation_level is set to "AUTOCOMMIT" by default. 

There are other isolation levels which can be chosen as well 

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/901cf84c-d1bc-47f6-b837-cf2154eb7e4e)

For more information check, this link on different transaction isolation levels. 

https://www.geeksforgeeks.org/transaction-isolation-levels-dbms/

# list_db_tables

## Parameters 
engine : Engine
 
A sqlalchemy `Engine` object 

## Explanation 
This method reads in a .yaml configuration file to connect to a database. 
Afterwards, it gets a list of all of the tables names present within the database to extract data from. 

If there are any issues, an Exception will be raised. 

## Example Usage 
let `engine` be a `SQLAlchemy` `Engine` object 
```
extractor = DatabaseExtractor() 

list_of_tables = extractor.list_db_tables(engine)

```

# upload_to_db

## Parameters 
- `dataframe` : A pandas dataframe object 

- `connection` : A database engine object 

- `table_name` (str) : The name of the table to be uploaded to the database

- `table_condition` (str) : The condition of the table, for when it is uploaded to the database 

## Explanation 

This method uploads tables to a datastore. 

By default, if the table already exists inside the datastore, its data is appended to that table.  

If the table has dependencies on other tables inside the database, an exception will be raised. 

The `table_connection` parameter has three options. By default, it is "append".  

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/e55d0617-50fb-471a-8674-822d529cf1bc)

- "replace"
- "append"
- "fail" 

## Example usage 

```
# Variables 

sample_data = {'col1': [0, 1, 2, 3], 'col2': pd.Series([2, 3], index=[2, 3])}
df = pd.DataFrame(data=sample_data, index=[0, 1, 2, 3])

connection = create_engine("postgresql+psycopg2://my_user:password123}@localhost:5432/mydb")

table_name = "test_table" 

# Uploading test_table to the datastore 
database_connection = DatabaseConnector() 

database_connection.upload_to_db(df, connection, "test_table")

# Using another table condition such as "replace"

database_connection = DatabaseConnector() 

database_connection.upload_to_db(df, connection, "test_table", table_condition="replace") 
 
```

