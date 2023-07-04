# DatabaseExtractor() 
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

## _is_valid_url(url : str)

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