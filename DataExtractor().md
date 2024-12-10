This class is responsible for extracting the data from various sources. 

This class contains the following methods 

- [__init__](#__init__)
- [read_rds_table](#read_rds_table) 
- [retrieve_pdf_data](#retrieve_pdf_data)
- [read_s3_bucket_to_dataframe](#read_s3_bucket_to_dataframe)
- [_validate_s3_url](#_validate_s3_url)
- [_parse_s3_url](#_parse_s3_url)
- [read_json_local](#read_json_local)
- [extract_currency_conversion_data](#extract_currency_conversion_data)
- [read_json_from_s3](#read_json_from_s3)
- [parse_s3_url_json](#parse_s3_url_json)
- [_is_valid_url](#_is_valid_url)

# __init__

This class takes no parameters upon being called. 
As such, it can be instantiated like so

````
# Instantiating an instance of the class
extractor = DatabaseExtractor() 
````

# read_rds_table
## Parameters 

table_name : str 

The name of the table from the source database 

engine : Engine

A `SQLAlchemy` `Engine` object

## Explanation 
This method reads in a table from a database into a pandas DataFrame  by using a SQLAlchemy` `Engine` object.

The DataFrame is then returned as a result of calling pandas' `.read_sql_table()` method.  

However, should the connection fail due to an `OperationalError`, table will not be read, and an exception will be raised. 

## Example Usage 

Where `engine` is a `SQLAlchemy` Engine` object.
 
```
extractor = DatabaseExtractor() 

df = extractor.read_rds_table(
"test_table", engine
)
```


# retrieve_pdf_data

## Parameters
link_to_pdf : str 
The the link to the pdf file 

## Explanation 

This method reads in a link to a pdf file and then returns a pandas DataFrame. 

Firstly, it will check if the link to the pdf file is a valid url using the _is_valid_url method. 

If it is not a valid url, a ValueError will be raised. 

Should the validation succeed, the method will then try to read in the PDF table from the pdf link using tabula. 

If the table is successfully read in, all tables will be concatenated into one single pandas DataFrame. 

After which, the index will be reset, and the combined DataFrame will be returned under the variable combined_table. 

If a pdf table cannot be found within the pdf link, the user will be shown the message "No tables found in PDF" 
from which an empty pandas DataFrame will be returned. 

## Example Usage 

```
extractor = DatabaseExtractor() 

df = extractor.read_pdf_data(
"https://data-usage-public.s3.eu-west-2.amazonaws.com/test_details.pdf"
)
```

# read_s3_bucket_to_dataframe 

### Parameters 
s3_url

the url of the s3_bucket hosted on AWS

## Explanation 
The method checks if the s3_url is valid by calling the [_validate_s3_url](#_validate_s3_url) method. 

If the validation fails, then a ValueError will be raised. 

If it is successful, then the url will be parsed using the [_parse_s3_url](#_parse_s3_url) method. 

Afterwards, the .csv file will be read into a pandas dataframe. 

If there any issues, an Exception will be raised. 

## Example Usage

```
extractor  = DatabaseExtractor() 

extractor.read_s3_bucket_into_dataframe(
    "s3://data-usage-public/test.csv"
)
```


# _validate_s3_url

## Parameters 
s3_url : str 

The url to the s3_bucket 

## Explanation 
This method uses a regex pattern to validate the s3_url pattern. 

The method will return True if the url passed into the method matches the regex pattern, False if it does not. 

This method is passed into the [read_s3_bucket_to_dataframe](#read_s3_bucket_to_dataframe) method to validate the s3_url before parsing it. 

Example Usage 

```
extractor = DatabaseExtractor() 

valid_url = extractor._validate_s3_url("s3://data-usage-public/test.csv") 

invalid_url = extractor._validate_s3_url("Not an S3 URL")

print(valid_url)
print(invalid_url) 

```

Outputs 

```
True 
False
```

# _parse_s3_url 

## Parameters 
s3_url 

The url to the s3 bucket. 

## Explanation 

This method takes in the url for an s3_bucket, splits its url and extracts the bucket name and key from said s3_bucket. 

Upon completion, the method returns the bucket_name and key as a Tuple. 

## Example Usage 

```
extractor = DatabaseExtractor() 

bucket_name, key = extractor._parse_s3_url("s3://data-usage-public/test.csv")

print(bucket_name) 
print(key) 
```

Output 

```
data-usage-public 
test.csv
```

# read_json_local 

## Parameters 

file_pathway 

The file_pathway to the .json file 

## Explanation 

This method takes in a file_pathway to a .json file and returns the outputs of said .json file as a Pandas DataFrame. 

Currently, it is used to read in the country_data.json file as a Pandas DataFrame. 

Should the code run into any problems, an Exception will be raised, with a suggestion to check the file_pathway. 

## Example Usage 

```
extractor = DatabaseExtractor() 

df = extractor.read_json_local("country_data.json") 

```

# extract_currency_conversion_data

## Parameters 
page_url : str 

The url of the website

table_body_xpath : str 

The xpath which represents the web element of table body (tbody) element. 

timestamp_xpath : str 

The xpath which represents the web element for the timestamp of the what is on the website. 

data_headers : list 

A list of headers for the .csv file 

file_name : str 

The name of the file which will be exported to a .csv file. 

## Explanation 
This method is designed to extract table data from a webiste using Selenium's Webdriver. 

This is done by creating an instance of the [CurrencyRateExtractor()](https://github.com/WayneRose-95/MultiRelational_Database/wiki/CurrencyRateExtractor()) class from the currency_rate_extractor.py script
 
The table data is saved to a file of the users' choice. 

After exporting the file into a .csv, the method returns the raw_data as a dataframe and the timestamp extracted from the website as a Tuple. 

The method will raise an exception if it is unable to extract the information from the website.  


## Example Usage 

```
extractor = DatabaseExtractor() 

dataframe, timestamp = extractor.extract_currency_conversion_data(
       "https://www.x-rates.com/table/?from=GBP&amount=1",
        '//table[@class="tablesorter ratesTable"]/tbody',
        '//*[@id="content"]/div[1]/div/div[1]/div[1]/span[2]',
        ["currency_name", "conversion_rate", "conversion_rate_percentage"],
        "currency_conversions"       
) 

```
 
# read_json_from_s3
This method is designed to read in a .json file into a pandas DataFrame from an s3 bucket. 

## Parameters 
bucket_url : str

The url to the s3_bucket hosted on AWS. 

## Explanation 
The method validates the s3_url first before reading the .json file into a pandas DataFrame object. 

An exception will be raised if there is an error retrieving data from the s3_bucket.  

## Example Usage

```
extractor = DatabaseExtractor() 

test_data = extractor.read_json_from_s3(
    "https://data-usage-public.s3.eu-west-3.amazonaws.com/test_details.json"
)

```

# read_s3_url_json 

## Parameters 
url : str 

A link to the url of the s3_bucket hosted on AWS 

## Explanation 
A method which parses an s3_url, and returns the name of the bucket and the key of the bucket. 

The method uses a regex pattern to validate the s3_url. 

If the url is valid, then the method will return the name of the bucket and the key as a Tuple. 

Else, it will set the name of the bucket and the keys of the bucket to None and return them as a Tuple. 

## Example Usage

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




# _is_valid_url

A private method, which validates if a url is a valid url. 

## Parameters 

url : str

The url to the site passed as a string.

## Explanation
 
This method returns the scheme and the netloc of the url, which are strings representing the url. 

If both variables return non-empty strings, then the method will return True. 

However, if either string is empty, then the method will return False. 

## Example usage 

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