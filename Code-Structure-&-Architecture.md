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

