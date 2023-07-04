This class is responsible for extracting the data from various sources. 

Upon initialisation, the class creates an instance from the [DatabaseConnector](#DatabaseConnector) class from the [database_utils.py](#database_utils.py) script. 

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

## read_json_from_s3
This method is designed to read in a .json file into a pandas DataFrame from an s3 bucket. 

### Parameters 
bucket_url : str
The url to the s3_bucket hosted on AWS. 

### Explanation 
The method validates the s3_url first before reading the .json file into a pandas DataFrame object. 

An exception will be raised if there is an error retrieving data from the s3_bucket.  

### Example Usage

```
extractor = DatabaseExtractor() 

test_data = extractor.read_json_from_s3(
    "https://data-usage-public.s3.eu-west-3.amazonaws.com/test_details.json"
)

```

## read_s3_url_json 

### Parameters 
url : str 
A link to the url of the s3_bucket hosted on AWS 

### Explanation 
A method which parses an s3_url, and returns the name of the bucket and the key of the bucket. 

The method uses a regex pattern to validate the s3_url. 

If the url is valid, then the method will return the name of the bucket and the key as a Tuple. 

Else, it will set the name of the bucket and the keys of the bucket to None and return them as a Tuple. 

### Example Usage

```
extractor = DatabaseExtractor() 

valid_url = extractor.parse_s3_url_json(
    "https://data-usage-public.s3.eu-west-3.amazonaws.com/test_details.json"
)

invalid_url = extractor.parse_s3_url_json(
    "This is not a valid URL" 
)
print(valid_url) 
print(invalid_url) 
```

Output 

```
("data-usage-public", "test_details.json") 
(None, None) 
```




## _is_valid_url

A private method, which validates if a url is a valid url. 

### Parameters 

url : str
The url to the site passed as a string.

### Explanation
 
This method returns the scheme and the netloc of the url, which are strings representing the url. 

If both variables return non-empty strings, then the method will return True. 

However, if either string is empty, then the method will return False. 

### Example usage 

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