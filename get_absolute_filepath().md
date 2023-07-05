## Parameters 

`file_name` (str) :  The name of the file to access. 

`file_directory` (str) : The directory of where the file is located. 


## Explanation 
This function retrieves the absolute file path of the current script. 

It is used within the python scripts: 

- data_cleaning.py 
- database_utils.py 
- data_extraction.py 
- currency_rate_extraction.py 
- sql_transformations.py 

To get the absolute file paths to the credentials and source_data_files directories. 

The function returns the absolute file_path of the current script. 


## Example Usage
Assuming the following file structure

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/91aeff0c-ed42-4a47-9d99-d65c208c05ac)

We would like to access the db_creds_template.yaml file from the database_scripts/data_extraction.py file 

For any parameter in this .py file which requires a path to a file such as read_rds_table. 

The function can be either: 

1. Assigned to a variable, which can be passed in as an argument to the method 
2. Passed in as an argument of the method directly. 

Both options are valid 

#### Example of 1. 

```
credentials_file_path = get_absolute_filepath("db_creds_template.yaml", "credentials")
extractor = DatabaseExtractor() 

extractor.read_rds_table(credentials_file_path) 
```

#### Example of 2. 

```
extractor = DatabaseExtractor() 

extractor.read_rds_table(get_absolute_filepath("db_creds_template.yaml", "credentials")) 
```


