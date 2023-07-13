Information about the DataCleaning Class 

The DataCleaning class is designed to clean data from the various source systems, apply data transformations, and upload the cleaned data to a target datastore. 

It provides methods for cleaning and transforming data within a pandas DataFrame. 

The class contains the following methods 

- [__init__](#__init__)
- [clean_user_data](#clean_user_data)
- [clean_store_data](#clean_store_data)
- [clean_card_details](#clean_card_details) 
- [clean_orders_table](#clean_orders_table) 
- [clean_time_event_table](#clean_time_event_table)
- [clean_product_table](#clean_product_table)
- [clean_currency_table](#clean_currency_table)
- [clean_currency_exchange_rates](#clean_currency_exchange_rates) 
- [load_dimension_table](#load_dimension_table)
- [_upload_to_database](#_upload_to_database)
- [add_new_rows](#add_new_rows)
- [convert_to_kg](#convert_to_kg)
- [convert_text_file_to_dict](#convert_text_to_dict)
- [clean_dates](#clean_dates)

From these methods the following function 

- [perform_data_cleaning](#perform_data_cleaning)

Is called to combine each of the methods from the class into a function which performs the data cleaning process. 

# __init__ 

When initialising this class, the __init__ constructor is called when creating an instance of the DataCleaning class. 

It takes a datastore_config_file_name as a parameter, which represents the name of the configuration file used to connect to the target datastore. 

## Example Usage 

```
data_cleaning = DataCleaning('datastore_config.yaml') 

```

# clean_user_data 

## Parameters
- `source_table_name` (str): The table name in the source database from which data needs to be extracted and cleaned.

- `source_database_config_file_name` (str): The name of the config file used to connect to the source database.

- `datastore_table_name` (str): The name of the table where the cleaned data will be uploaded to the target datastore.

## Explanation 

This method is used to clean user data from the source database table specified by the source_table_name parameter.  
It reads the table into a pandas DataFrame, performs data cleaning operations, such as date formatting and dropping rows with null values in date columns, and sets appropriate data types for certain columns.


## Example Usage 

```
cleaned_data = data_cleaning.clean_user_data('source_users', 'source_db_config.yaml', 'cleaned_users')
```
# clean_store_data 

## Parameters

- `source_table_name` (str): The table name in the source database.

- `source_database_config_file_name` (str): The name of the config file used to connect to the source database.

- `datastore_table_name` (str): The name of the table which will be uploaded to the datastore.

## Explanation

The clean_store_data method reads store_data from an RDS as a Pandas DataFrame, cleans it using Pandas, 
and uploads it to the datastore.

## Example Usage

```
data_cleaning = DataCleaning('datastore_config.yaml')
my_object.clean_store_data('source_table', 'config_file.yaml', 'store_data')
```
# clean_card_details 

## Parameters

- `link_to_pdf` (str) : The link to the PDF file.
- `datastore_table_name` (str) : The name of the table to be uploaded to the datastore.

## Explanation
The clean_card_details method cleans a PDF file with card details and uploads it to a datastore.

## Example Usage

data_cleaning = DataCleaning("datastore_config.yaml")
data_cleaning.clean_card_details('https://www.examplepdf.com', 'card_details')


# clean_orders_table 

## Parameters
- `source_table_name`(str): The name of the table in the source database.
- `source_database_config_file_name` (str): The name of the configuration file for the source database.
- `datastore_table_name` (str): The name of the table to be uploaded to the datastore.

## Explanation
The `clean_orders_table` method performs data cleaning operations on the `orders_table`. 
This is the fact table of the STAR Schema database, from which all of the other dimension tables connect to it.  
It reads the table from the source database, drops unnecessary columns, and uploads the cleaned table to the datastore.

## Example Usage

```
data_cleaning = DataCleaning('datastore_config.yaml')
data_cleaning.clean_orders_table('source_table', 'config_file.yaml', 'orders_table')
```

# clean_time_event_table 

## Parameters
- `s3_bucket_url` (str): The URL of the AWS S3 bucket containing the time_dimension table.
- `datastore_table_name` (str): The name of the table to be uploaded to the datastore.

## Explanation

The clean_time_event_table method reads the time_dimension table from an AWS S3 bucket,
performs data cleaning operations, and uploads the cleaned table to the datastore.

## Example Usage

```
data_cleaning = DataCleaning('datastore_config.yaml')
data_cleaning.clean_time_event_table('link_to_s3_url', 'time_event_table')
```
Where 'link_to_s3_url' is  the link to the S3 Bucket hosted on AWS. 
Replace the 'link_to_s3_url' with the link to the S3 Bucket 


# clean_product_table

## Parameters
- `s3_bucket_url` (str): The link to the S3 bucket where the CSV file is located.
- `datastore_table_name` (str): The name of the table to be uploaded to the datastore.

## Explanation

This method reads a CSV file from an S3 bucket, performs data cleaning operations, and then uploads the cleaned data to a datastore. The cleaning operations include filtering rows, converting data types, stripping characters, applying a conversion method, dropping null values, setting the index, adding new columns, rearranging columns, and adding new rows.

## Example Usage

```
cleaner = DataCleaning('datastore_config.yaml')
cleaned_products = cleaner.clean_product_table("s3://bucket/products.csv", "cleaned_products")
```

# clean_currency_table

## Parameters

- `source_file_name` (str): The name of the source file containing currency data.
- `country_code_subset` (list): A list of country codes used to filter the currency table.
- `datastore_table_name` (str): The name of the table to be uploaded to the datastore.

## Explanation

This method reads a JSON file containing currency data, performs data cleaning operations, filters rows based on the provided country codes, and then uploads the cleaned data to a datastore. The cleaning operations include resetting the index, setting column names, adding a new column for indexing, rearranging columns, and adding new rows.

## Example Usage

```
cleaner = DataCleaning('datastore_config.yaml')
cleaned_currency = cleaner.clean_currency_table("currency_data.json", ["USD", "EUR"], "cleaned_currency")
```

# clean_currency_exchange_rates

## Parameters

- `page_url` (str): The URL of the web page containing currency exchange rate data.
- `table_body_xpath` (str): The XPath expression to locate the table body element on the web page.
- `timestamp_xpath` (str): The XPath expression to locate the timestamp element on the web page.
- `data_headers` (list): A list of headers for the currency exchange rate data table.
- `source_file_name` (str): The name of the source file containing additional currency data.
- `currency_mapping_document_name` (str): The name of the text file containing currency code mappings.
- `currency_code_subset` (list): A list of currency codes used to filter the currency exchange rate table.
- `datastore_table_name` (str): The name of the table to be uploaded to the datastore.

## Explanation
This method extracts currency exchange rate data from a web page using Selenium's Webdriver, performs data cleaning operations, applies currency code mappings, adds a new row, sets the index, adds an indexing column, rearranges columns, filters rows based on the provided currency codes, adds new rows, and then uploads the cleaned data to a datastore.

## Example Usage

```
cleaner = DataCleaning('datastore_config.yaml')
cleaned_exchange_rates = cleaner.clean_currency_exchange_rates(
    "https://example.com/rates",
    "//table/tbody",
    "//div[@class='timestamp']",
    ["Currency", "Rate"],
    "currency_data.json",
    "currency_mappings.txt",
    ["USD", "EUR", "GBP"],
    "cleaned_exchange_rates"
)
```
# load_dimension_table 

## Parameters 
- `datastore_land_table` (pd.DataFrame) : A dataframe containing data created from the clean methods. 
- `datastore_table_name`(str) : The name of the table to be uploaded to the datastore 
- `mapping` (dict) = None : An optional parameter to apply mapping to the dataframe. By default, it is None 
- `subset` (list) = None : An optional parameter to filter the dataframe by a list of values. By defult, it is None 
- `additional_rows` (list) = None : An optional parameter to add additional rows to the start of the dataframe. By default, it is None 

Returns: 
- `dimension_table` (pd.DataFrame) : A DataFrame which contains the dimension table 

## Explanation 

This method uploads a dimension table to the datastore using the cleaned dataframe returned from the clean methods. 

The method has multiple optional parameters which are set to None by default 

- `mapping`
- `subset`
- `additional_rows`

Below is an extract of the source code explaining the logic for when each of the optional parameters are applied 

```
        if mapping:
            # Apply the mapping to the specified column
            datastore_land_table = datastore_land_table.assign(
                availability=datastore_land_table["availability"].map(mapping)
            )

        if subset:
            try:
                # Filter rows based on the specified subset
                datastore_land_table = datastore_land_table[
                    datastore_land_table["country_code"].isin(subset)
                ]
            except KeyError:
                datastore_land_table = datastore_land_table[
                    datastore_land_table["currency_code"].isin(subset)
                ]

        if additional_rows:
            # Add additional rows to the start of the table
            additional_rows_df = pd.DataFrame(additional_rows)
            datastore_land_table = pd.concat(
                [additional_rows_df, datastore_land_table]
            ).reset_index(drop=True)
```

## Example Usage

Assuming that there is a land_table which looks like this: 

| A  | B  | C |
| :--:| :---: | :--:|
| 1 | 2 | 3 |
| 4 | 5 | 6 | 


```
# using additional_rows 
cleaner = DataCleaning('datastore_config.yaml')
cleaner.load_dimension_table(land_table, "land_test_data", additional_rows=[{"A" : -1, "B": 0, "C": 2}])
```
Output 

| A  | B  | C |
| :--:| :---: | :--:|
|-1| 0 | 2 |
| 1 | 2 | 3 |
| 4 | 5 | 6 | 

```
# using subset 
cleaner = DataCleaning('datastore_config.yaml')
cleaner.load_dimension_table(land_table, "land_test_data", subset=[1, 2, 3])
```

Output 

| A  | B  | C |
| :--:| :---: | :--:|
|NaN|  NaN  | 2 |
| 1 | 2 | 3 |


Using mapping 

```
cleaner = DataCleaning('datastore_config.yaml')
cleaner.load_dimension_table(land_table, "land_test_data", mapping={1 : True, 2 : False})
```

Output 

| A  | B  | C |
| :--:| :---: | :--:|
| True | False | 3 |
| 4 | 5 | 6 | 

The optional parameters can be combined for multiple use cases. 

# _upload_to_database

## Parameters

- `dataframe` (pd.DataFrame): The pandas DataFrame containing the cleaned data to be uploaded to the target datastore.

- `database_engine`: The database engine used to connect to the target datastore. This should be created during the initialization of the DataCleaning class.

- `datastore_table_name` Optional(str): The name of the table to which the data will be uploaded in the target datastore.

- `dimension_table_name` Optional(str) : The name of the dimension table to be uploaded to the target datastore 


## Explanation

This method is used to upload the cleaned data in the pandas DataFrame to the target datastore. 

It uses the upload_to_db method from the DatabaseConnector class to perform the upload operation.

## Example Usage

```
data_cleaning = DataCleaning("datastore_config.yaml")
data_cleaning._upload_to_database(cleaned_data, data_cleaning.engine, 'cleaned_users')
```
If the `dimension_table_name` parameter is selected, then when uploaded the data will be appended to the target table. 

Please note that the _upload_to_database method is intended for internal use within the DataCleaning class and should not be called directly from outside the class.


# add_new_rows 

## Parameters: 

- `rows_to_add` (list): A list of dictionaries containing the rows to be added to the DataFrame. Each dictionary represents a row.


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
# convert_to_kg

## Parameters
- `weight`: The numerical weight of the object.

## Explanation
The `convert_to_kg` method is a utility method that standardizes weights into kilograms (kg). It accepts a weight value and performs the necessary conversions to return the weight in kg. It handles different formats such as 'kg', 'g', 'ml', 'oz', and multipack weights.

## Example Usage
```
my_object = DataCleaning()
my_object.convert_to_kg(150)  # Output: 150.0
my_object.convert_to_kg('250g')  # Output: 0.25
my_object.convert_to_kg('12 x 100g')  # Output: 1.2
my_object.convert_to_kg('8oz')  # Output: 0.23
```

# convert_text_file_to_dict

## Parameters
- `text_file_name`: The name of the text file to be converted.

## Explanation
The convert_text_file_to_dict method reads a text file and converts its contents into a dictionary. Each line of the file is treated as a key-value pair, with the key and value separated by a comma. The method returns the resulting dictionary.

Example Usage
Assuming the contents of the text file named 'mapping.txt' are as follows:

```
key1,value1
key2,value2
key3,value3
```

```
my_object = DataCleaning()
my_object.convert_text_file_to_dict('mapping')  
```

Output 

```
Output: {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
```

# clean_dates

## Parameters
`date`: A date object.

## Explanation

The clean_dates method is a utility method to clean and standardize dates extracted from data sources. It accepts a date object and applies specific formatting rules to convert the date into a datetime format. It handles different date formats, such as 'YYYY-MM-DD', 'YYYY/MM/DD', and 'YYYY Month DD'.

## Example Usage

```
my_object = DataCleaning()
my_object.clean_dates('2022-12-31')  # Output: 2022-12-31 00:00:00
my_object.clean_dates('2022/12/31')  # Output: 2022-12-31 00:00:00
my_object.clean_dates('2022 June 15')  # Output: 2022-06-15 00:00:00
```

# perform_data_cleaning 

## Parameters 

- `target_datastore_config_file_name` : The name of the config_file which connects to the users' target datastore 
- `source_config_file_name` : The name of the config_file which connects to the AWS RDS source database
- `currency_code_mapping_file_name` : The name of the file / filepath to the 
[currency_code_mapping.txt](https://github.com/WayneRose-95/MultiRelational_Database/wiki/Project-Structure#currency_code_mappingtxt) file

- `country_data_source_file_name` : The name of the file / filepath to the 
[country_data.json](https://github.com/WayneRose-95/MultiRelational_Database/wiki/Project-Structure#country_datajson) file 
- `currency_conversion_output_file_name` : The name of the .csv file which is output from the [extract_currency_conversion_data](https://github.com/WayneRose-95/MultiRelational_Database/wiki/DatabaseExtractor()#extract_currency_conversion_data) method. 
Or the [clean_currency_exchange_rates](https://github.com/WayneRose-95/MultiRelational_Database/wiki/DataCleaning()#clean_currency_exchange_rates) method.

## Explanation 

This function creates an instance of the DataCleaning class, and then calls cleaning methods to create and upload the tables to the datastore. 

Firstly, it creates and land_tables in the datastore 

Using these methods 
- [clean_user_data](#clean_user_data)
- [clean_store_data](#clean_store_data)
- [clean_card_details](#clean_card_details) 
- [clean_orders_table](#clean_orders_table) 
- [clean_time_event_table](#clean_time_event_table)
- [clean_product_table](#clean_product_table)
- [clean_currency_table](#clean_currency_table)
- [clean_currency_exchange_rates](#clean_currency_exchange_rates) 

The methods are then repeated with different parameters to create the facts and dimensions. 

