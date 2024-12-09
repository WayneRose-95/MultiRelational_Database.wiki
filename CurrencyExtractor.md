Given a url to a website, this class is responsible for extracting currency data from said url. 

The website must have a table of currencies like so 

![image](https://github.com/user-attachments/assets/7e861a4e-cf65-459a-9044-735621506869)


# Attributes 

-`url` `(str)`: The url of the website 

# Methods 

- __init__ 
- read_html_data()
- html_to_dataframe()
- merge_dataframes()
- convert_columns() 
- save_data() 

## __init__ 

To instantiate this class, a url to a website must be passed in as an argument. 

### Example usage 

```
# Instantiating the class 
currency = CurrencyExtractor('https://www.iban.com/exchange-rates') 

```
## read_html_data()

Given a url, the structure of the website is read in using the `urllib.request` library. 

This returns a `_UrlopenRet` object, which allows the html data to be passed into future methods. 

### Returns 

- `html` : `_UrlopenRet`

### Example Usage 


```
# Instantiating the class 
currency = CurrencyExtractor('https://www.iban.com/exchange-rates')

# Calling the method 
html_data = currency.read_html_data()

```

## html_to_dataframe 

Given html data, this method returns a pandas dataframe using the `pd.read_html()` method. 

### Parameters 

- `html` : `_UrlopenRet`
 
  The html data extracted from the website. 

- `index_number` : `int` 

  The index representing the html table extracted. 

### Returns 

- `html_datatable` : `pd.DataFrame` 
  
  A pandas dataframe representing the html data. 
### Example Usage 

```
# Instantiating the class 
currency = CurrencyExtractor(https://www.sampleurl.com)

# Reads in the html_data from the website 
html_data = currency.read_html_data()

# Extracts the first set of data from the website
df = currency.html_to_dataframe(html_data, 0)

```

## merge_dataframes

Given two pandas dataframes, this method returns a merged version of the two dataframes. 
The resultant merge is dependent on the `join_clause` used. 

### Parameters 

`join_clause` : `str` 
 
 The join clause used to join the two tables together. 

 Accepted Values are: `"left"`, `"right"`, `"inner"`, `"cross"` and  `"outer"`.

### Returns 

- `combined_df` : `pd.DataFrame` 
 
  A dataframe representing the combined dataframes.

### Example Usage 

Given two dataframes `df1` and `df2` 

```
# Instantiating the class 
currency = CurrencyExtractor(https://www.sampleurl.com)

combined_df = currency.merge_dataframes("left", df1, df2) 

```

## convert_columns 
Given a pandas dataframe, the method returns a list of columns to assign to the pandas dataframe. 

### Parameters 

- `dataframe` : `pd.DataFrame` 

The dataframe which contains the columns 

- `column_names` : `list` 

The names of the columns 

### Returns 

- `column_names` : `list` 

  A list of column_names representing the names of the columns in the pandas dataframe 

### Example Usage 

Given a pandas dataframe `df` and a list of columns `["currency_name", "conversion_rate", "conversion_rate_percentage"]`

```
# Instantiating the class 
currency = CurrencyExtractor(https://www.sampleurl.com)

# Calling the method
dataframe_columns = currency.convert_columns(df, 
     ["currency_name", "conversion_rate", "conversion_rate_percentage"]
)
```

## save_data 

Given a dataframe, file_name and a list of columns, this method to saves the extracted currency data to a file. 

`NOTE`:  only `.csv` files are supported 

### Parameters 

`raw_data` : `pd.DataFrame` 
        
The dataframe to be saved into a .csv file 

`file_name` : `str` 

The name of the file to save. 

The file_name can be a single file or a file_pathway. 

`headers` : `list` 
        
The names of the dataframe columns 

### Returns 

`None` 

### Example Usage 

Given a `dataframe` `combined_table` 

`file_name` `'currency_conversion'`

`headers` `["currency_name", "conversion_rate", "conversion_rate_percentage"]`



```
# Instantiating the class 
currency = CurrencyExtractor(https://www.sampleurl.com)

# Calling the method
currency_ext.save_data(
        combined_table,
        'currency_conversion,
        ["currency_name", "conversion_rate", "conversion_rate_percentage"],
    )
```

