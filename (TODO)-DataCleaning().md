Information about the DataCleaning Class 

The DataCleaning class is designed to clean data from the various source systems, apply data transformations, and upload the cleaned data to a target datastore. 

It provides methods for cleaning and transforming data within a pandas DataFrame. 

The class contains the following methods 

- __init__ 
- clean_user_data
- clean_store_data
- clean_card_details 
- add_new_rows
- _upload_to_database

# __init__ 

When initialising this class, the __init__ constructor is called when creating an instance of the DataCleaning class. 

It takes a datastore_config_file_name as a parameter, which represents the name of the configuration file used to connect to the target datastore. 

## Example Usage 

```
data_cleaning = DataCleaning('datastore_config.yaml') 

```

# clean_user_data 

## Parameters
source_table_name (str): 

The table name in the source database from which data needs to be extracted and cleaned.

source_database_config_file_name (str):

The name of the config file used to connect to the source database.

datastore_table_name (str): 

The name of the table where the cleaned data will be uploaded to the target datastore.

## Explanation 

This method is used to clean user data from the source database table specified by the source_table_name parameter.  
It reads the table into a pandas DataFrame, performs data cleaning operations, such as date formatting and dropping rows with null values in date columns, and sets appropriate data types for certain columns.


## Example Usage 

```
cleaned_data = data_cleaning.clean_user_data('source_users', 'source_db_config.yaml', 'cleaned_users')
```


# add_new_rows 

## Parameters: 

rows_to_add (list): 

A list of dictionaries containing the rows to be added to the DataFrame. Each dictionary represents a row.


## Explanation

This static method is used to add new rows to the beginning of a DataFrame. 

The method takes a list of dictionaries (rows_to_add) as input and converts it to a pandas DataFrame, which is then appended to the original DataFrame.

## Example Usage 

```
new_rows = [
    {"user_key": -1, "first_name": "Not Applicable", "last_name": "Not Applicable"},
    {"user_key": 0, "first_name": "Unknown", "last_name": "Unknown"}
]
new_rows_addition = DataCleaning.add_new_rows(new_rows)

```

# _upload_to_database

## Parameters

dataframe (pd.DataFrame): 

The pandas DataFrame containing the cleaned data to be uploaded to the target datastore.

database_engine: 

The database engine used to connect to the target datastore. 
This should be created during the initialization of the DataCleaning class.


datastore_table_name (str): 

The name of the table to which the data will be uploaded in the target datastore.


## Explanation

This method is used to upload the cleaned data in the pandas DataFrame to the target datastore. 

It uses the upload_to_db method from the DatabaseConnector class to perform the upload operation.

## Example Usage

```
data_cleaning._upload_to_database(cleaned_data, data_cleaning.engine, 'cleaned_users')
```

Please note that the _upload_to_database method is intended for internal use within the DataCleaning class and should not be called directly from outside the class.


# clean_store_data 

## Parameters

source_table_name (str): The table name in the source database.

source_database_config_file_name (str):

The name of the config file used to connect to the source database.
datastore_table_name (str): 

The name of the table which will be uploaded to the datastore.

## Explanation
The clean_store_data method reads store_data from an RDS as a Pandas DataFrame, cleans it using Pandas, 
and uploads it to the datastore.

## Example Usage

```
data_cleaning = DataCleaning()
my_object.clean_store_data('source_table', 'config_file.yaml', 'store_data')
```
# clean_card_details 

## Parameters
link_to_pdf : str 

The link to the PDF file.
datastore_table_name : str 

The name of the table to be uploaded to the datastore.

## Explanation
The clean_card_details method cleans a PDF file with card details and uploads it to a datastore.

## Example Usage

data_cleaning = DataCleaning("datastore_config.yaml")
data_cleaning.clean_card_details('https://www.examplepdf.com', 'card_details')