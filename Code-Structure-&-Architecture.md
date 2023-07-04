# Overview 

Information Regarding the various classes and files within the source code and how they are used

# database_scripts directory
Contains the main python scripts, which perform database operations. 

There are five main python scripts 

- currency_rate_extraction.py 
- data_cleaning.py 
- data_extraction.py 
- database_utils.py 
- sql_transformations.py 

Each of these scripts has their own class. 

Below is a table of each script and the class it contains. 
| Python Script | Class | 
| ------------- | ----- |
| currency_rate_extraction.py | CurrencyRateExtractor | 
| data_cleaning.py | DataCleaning | 
| data_extraction.py | DatabaseExtraction |
| database_utils.py | DatabaseConnector | 
| sql_transformations.py | SQLTransformations | 


## DatabaseConnector() 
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

### read_database_credentials(config_file : yaml)
Reads database credentials from a .yaml file. 

Where config_file =  the file path to the directory where the .yaml file is located. 
 
Returns a dictionary containing key-value pairs of the .yaml file. 

If the user does not pass in a .yaml file then, a ValueError will be raised. 

If the pathway to the file cannot be found then a FileNotFoundError will be raised. 

Else if the user passes in an invalid .yaml file then a YAMLError will be raised.  

Example usage: 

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

### create_connection_string(config_file_name)
Creates a string based on the dictionary returned from the read_database_credentials method. 

Where config_file_name = the file pathway to the config_file. 

This method calls the read_database_credentials method, and uses the dictionary returned from it to create a connection string, which opens connections to the database. 

Example usage 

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

### initialise_database_connection(config_file_name)
This method is used to establish a connection to the database. 

Where config_file_name = the file pathway to the config_file. 

This method uses the connection string created from the create_connection_string method. 

The method returns a database_engine which is created from sqlalchemy's create_engine function. 

If the connection is successful, the database_engine will be returned, and the user will be shown a message stating the connection was successful. 

If the database connection is unsuccessful, an OperationalError will be raised. 

### upload_to_db(dataframe : pd.DataFrame, connection, table_name : str) 
This method uploads tables to a datastore. 

Where dataframe = a pandas dataframe 
      connection = a database engine object 
      table_name = the name of the table to be uploaded to the database 

Example usage 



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

## DatabaseExtractor() 
This class is responsible for extracting the data from various sources. 

Upon initialisation, the class creates an instance from the [DatabaseConnector](#DatabaseConnector) class from the [database_utils.py](#database_utils.py)script. 

This allows for all methods to be used from the database_utils.py script inside the data_extraction.py script. 

This class takes no parameters upon being called. 
As such, it can be called like so

````
extractor = DatabaseExtractor() 
````

This class contains the following methods 

- list_db_tables 
- read_rds_table 
- retrieve_pdf_data
- read_s3_bucket_to_dataframe
- _validate_s3_url
- _parse_s3_url
- read_json_local
- extract_currency_conversion_data
- read_json_from_s3
- parse_s3_url_json
- _is_valid_url

### _is_valid_url(url : str)

A private method, which validates if a url is a valid url. 

Where url = The url to the site passed as a string. 

This method returns the scheme and the netloc of the url, which are strings representing the url. 

If both variables return non-empty strings, then the method will return True. 

However, if either string is empty, then the method will return False. 

Example usage: 

```
extractor = DatabaseExtractor() 

valid_url = extractor._is_valid_url(
"https://github.com/WayneRose-95/MultiRelational_Database/wiki/Code-Structure---Architecture"
) 
invalid_url = extractor._is_valid_url("This is not a url") 

print(valid_url)
print(invalid_url) 

```

Output 

````
True 
False 
````
## DataCleaning() 

## CurrencyRateExtractor() 

## SQLTransformations

## get_absolute_filepath()

# logs 

Various log files for the following python scripts 

- database_utils.py 
- data_extraction.py 
- data_cleaning.py
- main.py 
- sql_transformations.py 

These are notated as 

- database_utils.log
- data_extraction.log 
- data_cleaning.log
- main.log
- sql_transformations.log 


# sales_data directory 

## data_models 

## DDL 

## DML

## Tables 

## Views 

## Debugging

# source_data_files 

## codes-all_csv.csv 

## country_data.json

## currency_code_mapping.txt

## currency_conversions_test.csv

## currency_conversions.csv 

# testing 

## TestCurrencyRateExtraction() 

## TestDataCleaning() 

## TestDatabaseExtraction() 

## TestDatabaseConnector() 


# test_results 

Results of running the test_suite.py script. 

These results are outputted into .html documents for each test_module and sorted by datetime 


# .gitignore 

Follows the python template for .gitignore files. 
After creation of a config file, add the pathway to the config file to the .gitignore. 
This will prevent sensitive database credentials being uploaded to github. 

.ipynb files are ignored. Use the ipynb files to test the effects of pandas transformations on data tables. 

An example screenshot of the .gitignore file is shown below 

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/b808d17c-a0d1-4f89-b1cb-4cb86ce18026)

