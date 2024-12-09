# Deprecation 
`NOTE`: This class has been deprecated, please see [CurrencyExtractor](https://github.com/WayneRose-95/MultiRelational_Database/wiki/CurrencyExtractor)

The CurrencyRateExtractor class extracts data from a table within a currency conversion website. 

The class contains the following methods 

- [land_first_url](#land_first_url)
- [extract_timestamp](#extract_timestamp)
- [extract_table](#extract_table)
- [data_to_dataframe](#data_to_dataframe)
- [scrape_information](#scrape_information) 

# land_first_url 

## Parameters 

`page_url` (str) : The url of the webpage. 

## Explanation 

This method connects to the url of a webpage using Selenium Webdrivers' .get method. 
If the connection is successful, logs for the the python script will be updated stating the first page has been landed along with the url which was landed. 

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/1e1d2f0e-b110-497d-b26f-64fc040e82fd)

Otherwise, the logs will log an exception stating that there was an error landing the first page. 

## Example Usage 

```
currency_extractor = CurrencyRateExtractor() 

currency_extractor.land_first_url(
    https://www.x-rates.com/table/?from=GBP&amount=1
) 

```

# extract_timestamp 

## Parameters

`timestamp_xpath` (str) : The xpath representing the timestamp web element on the webpage 

## Explanation 

This method aims to extract the timestamp web element from the web page. 

If this method is successful, the text of the timestamp will be extracted, and returned as an output of the method. 

## Example Usage 

```
currency_extractor = CurrencyRateExtractor()

currency_extractor.extract_timestamp(
    '//div[@class="table"]'
) 

```

# extract_table 

## Parameters

`table_body_xpath` (str) : The xpath which represents the web element for the table on the website. 

## Explanation 

This method scrapes information from tables on the website, and returns a list of lists. 
Each nested list represents a row of the table. 

If the table cannot be read, an empty list will be returned. 

## Example Usage 

```
currency_extractor = CurrencyRateExtractor() 

currency_extractor.extract_timestamp(
    '//tbody[@class="table"]' 
) 
```

# data_to_dataframe 

## Parameters 

`data` : The data extracted from the website. 

`headers` : The headers the user sets for the dataframe. 

`file_name` : The name of the file exported to .csv 


## Explanation 

This method converts the data extracted from the website into a dataframe. 

Upon successful execution, the file will be exported to a file_path that the user desires. 

The method returns the raw_data variable as a pd.DataFrame

## Example Usage 

```
Variables 

data = ["British Pound", 1.0000, 1.0000]

columns = ["currency", "conversion", "percentage_change"]

```

```
currency_extractor = CurrencyRateExtractor() 

currency_extractor.data_to_dataframe(
    data, 
    columns, 
   "test.csv" 
) 
```


# scrape_information 

## Parameters 

`page_url` (str) :  The url to the webpage 

`table_body_xpath` (str) :  The web element which represents the table from the website. 

`timestamp_xpath` (str) : The xpath representing the timestamp web element on the webpage 

`data_headers` (list) :  A list of headers representing the column names of the dataframe. 

`file_name` (str) : The name of the file to be exported. 

## Explanation 

This method combines each of the methods from the previous classes to scrape the information from the website. 

It calls the following methods in order 

- land_first_url 
- extract_table 
- extract_timestamp 
- data_to_dataframe 

This method returns the dataframe and the timestamp as a Tuple. 

## Example Usage 

```
sample_extractor = CurrencyRateExtractor()
dataframe, timestamp = sample_extractor.scrape_information(

             "https://www.x-rates.com/table/?from=GBP&amount=1",
             '//table[@class="tablesorter ratesTable"]/tbody',
             '//*[@id="content"]/div[1]/div/div[1]/div[1]/span[2]',
             ["currency_name", "conversion_rate", "conversion_rate_percentage"],
             "currency_conversions.csv"
    ) 

```

