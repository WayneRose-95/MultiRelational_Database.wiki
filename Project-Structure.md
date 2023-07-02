# Overview
This page concerns the folder structure of this project, and what is inside each of the main folder directories listed within this project. 

The folder structure is defined as follows: 

**FOLDER STRUCTURE IMAGE PLACEHOLDER** 

This page will only provide an overview of the contents; with some brief descriptions of how each file is used where applicable. 

For a more in-depth look of how the python scripts and code works, please view the **Code Structure and Architecture** page. 
 

# Backups 
A directory containing backup files for the sales_data database. 

When making a change to the database, ensure that a backup is taken of the database before making the changes. 

# credentials 
A directory which contains configuration files to the database. 
There are two files: 
- db_creds_template.yaml 
- rds_creds_template.yaml 

These files are template files. 

Users will have to create their own files based on these templates, and call them within the methods of the python scripts. 

When creating files, ensure that these are added to the .gitignore. 
This will ensure that these database credentials are not uploaded to github, and cause security concerns. 

# database_scripts
This folder consists of the following scripts

- currency_rate_extraction.py
- data_cleaning.py
- data_extraction.py
- database_utils.py
- file_handler.py
- main.py 
- sql_transformations.py 

## currency_rate_extraction.py 

## data_cleaning.py 

## data_extraction.py 

## database_utils.py 

## file_handler.py 

## main.py 

## sql_transformations.py 



# logs 
A directory which is created when any of the python scripts within the **database_scripts** directory are run. 

These contain information on the processes which take place for each of the python scripts. 

The log files within the directory are as follows: 
- currency_rate_extractor.log
- data_cleaning.log
- data_extraction.log 
- database_utils.log 
- main.log
- sql_transformations.log

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/75e8db11-81b3-42ec-8fc1-525f13bffaf6)


Upon cloning the repository, there will be no logs directory, however, it is created when any of the python scripts are run. 

Log files are not uploaded to the remote git repository

The log files are defined in the first few lines of each of the database_scripts. 

Using data_extraction.py as an example: 

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/d7387c37-9d03-498a-b462-c78ab953467a)


# sales_data
Below is a diagram showing the contents of the sales_data folder 
![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/7b4b95f8-2284-4067-8ab5-34a3e201c606)
The sales_data directory consists of the following sub-directories 

- data_models
- DDL
- DML 
- Tables 
- Debugging
- Views

## data_models 

A directory consisting of images for the Entity Relationship Diagram (ERD) of the sales_data database.
 
The folder has two separate directories

- images 
- scripts 

### images 
Contains a .png file containing the latest version for an image of the ERD diagram. 
When adding new tables or adjusting relationships, update the image for the ERD diagram in version control. 

### scripts 
Contains a .pgerd file containing a script which can be imported into PGAdmin. 
This can be done via the following steps: 

- Open PGAdmin 
- Click on Servers and then open up your own database server. 
![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/5369b7c3-135e-409a-a21a-006edecace28)

- Click on your database, then click on Tools > New ERD Project (Beta) 
![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/8a2cca94-7a36-4e0a-90b6-a20665cb49e6)

- On the ERD window, click on the Folder icon highlighted below 
![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/72f47899-6b5a-4fdb-80e3-f54edb238e38)

- Navigate to the directory where the file is located. 
![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/9738839f-c5be-4075-a750-bf9f0b5b4c42)

- Click on the .pgerd file then click **Select**

## DDL 
This directory contains SQL scripts which contain Data Definition Language (DDL).

DDL statements 
- CREATE
- ALTER
- TRUNCATE
- DROP
- RENAME

## DML 
This directory contains SQL scripts which contain Data Manipulation Language (DML).

DML statements 
- SELECT 
- INSERT
- DELETE 
- UPDATE

## Tables 
This directory contains CREATE TABLE statements for each of the tables for the sales_data database. 
These SQL scripts are kept for housekeeping purposes in case of if a table is incorrectly dropped from the database. 

## Debugging 
A directory which involves SQL Scripts used to troubleshoot or debug any problems with the sales_data database. 
If any issues are found, and a SQL script is needed to debug or solve the issue, place the file within this directory. 

## Views 
A directory which contains SQL Views created as a result of  SQL queries to the sales_data database. 

# source_data_files
This directory contains source_data_files which are used within the database_scripts directory. 
![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/a5eaf488-f407-4552-a687-b94964e05640)

## country_data.json 
A .json file which contains data for countries, their currency codes and their respective symbols. 
When loading the .json file into python, ensure that UTF-8 encoding is enabled or an exception will be raised. 

An example record is shown below 

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/0978814f-6ed7-49fd-aac0-254aefff667d)

The .json file is used within the **data_extraction.py** script as a method of the **DatabaseExtraction** class called **read_json_local**

## currency_code_mapping.txt 
A .txt file which contains the names of currencies, and the codes, which they are mapped to. 
This file is called in the data_cleaning.py script as a method of the DataCleaning class called extract_currency_conversion_data. 
An example of some records of this file are shown below 
![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/5bc65d1a-a7dc-4dff-a5c8-2abdfe38b979)

## currency_conversions.csv
A .csv file which is created upon extracting the currencies, and their conversion rates. 
This file is always updated when either: 

- Within currency_rate_extraction.py, calling the **scrape_information** method from the **CurrencyExtractor** class 
- Within the data_extraction.py file, calling the **extract_currency_conversion_data** method from the **DatabaseExtractor** class
- Within the data_cleaning.py file, calling the **clean_currency_exchange_data** method from the **DataCleaning** class 

# test_results 
A directory containing test results from run the test_suite.py script from the testing folder. 
The results are .html files, which are output to their own directories sorted by a timestamp. 

# testing 

