A class which contains methods which allow for connections to databases, as well as 
uploading tables to databases. 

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

config_file : yaml 

The file path to where the .yaml file is located. 

## Explanation 
Reads database credentials from a .yaml file. 

Where config_file =  the file path to the directory where the .yaml file is located. 
 
Returns a dictionary containing key-value pairs of the .yaml file. 

If the user does not pass in a .yaml file then, a ValueError will be raised. 

If the pathway to the file cannot be found then a FileNotFoundError will be raised. 

Else if the user passes in an invalid .yaml file then a YAMLError will be raised.  

## Example usage: 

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
config_file_name 
The file pathway to the config_file. 

Creates a string based on the dictionary returned from the read_database_credentials method. 

This method calls the read_database_credentials method, and uses the dictionary returned from it to create a connection string, which opens connections to the database. 

## Example usage 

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
"postgresql+psycopg2://my_user:password123}@localhost:5432/mydb"
```

# initialise_database_connection(config_file_name)

## Parameters 

config_file_name
the file pathway to the config_file. 

## Explanation
This method is used to establish a connection to the database. 

This method uses the connection string created from the create_connection_string method. 

The method returns a database_engine which is created from sqlalchemy's create_engine function. 

If the connection is successful, the database_engine will be returned, and the user will be shown a message stating the connection was successful. 

If the database connection is unsuccessful, an OperationalError will be raised. 


# upload_to_db

## Parameters 
dataframe 
A pandas dataframe object 

connection 
A database engine object 

table_name : str 
The name of the table to be uploaded to the database

## Explanation 

This method uploads tables to a datastore. 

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
 
```
By default, if the table already exists inside the datastore, it is dropped and recreated. 

If the table has dependencies on other tables inside the database, an exception will be raised. 
