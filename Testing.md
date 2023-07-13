# Approach to Testing 
Unittests have been written by Python's Unittest module 

Below is a table showing the unittest script name, the test module, what module is being tested, and where it is used. 

| Test Script | Test Module |Python Module | Where Python Module is Used |
| ----------- | ---------- | ------------- | ------------- |
| test_currency_rate_extraction.py |TestCurrencyRateExtraction | CurrencyRateExtractor | currency_rate_extraction.py | 
| test_data_cleaning.py | TestDataCleaning | DataCleaning  | data_cleaning.py |
| test_data_extraction.py |TestDatabaseExtraction | DatabaseExtractor | data_extraction.py | 
| test_database_utils.py | TestDatabaseConnector | DatabaseConnector | database_utils.py |

When making changes, ensure all unittests pass before uploading. 
This can be verified by running the [test_suite.py](https://github.com/WayneRose-95/MultiRelational_Database/wiki/Project-Structure#test_suitepy) script after making the necessary changes. 
New test cases may be added or adjusted depending on the change.

The results of the [test_suite.py](https://github.com/WayneRose-95/MultiRelational_Database/wiki/Project-Structure#test_suitepy) script are placed inside the [test_results](https://github.com/WayneRose-95/MultiRelational_Database/wiki/Project-Structure#test_results) directory, with a timestamp. 

# Example of Test Results File 

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/14e3e7cb-92f5-4435-b594-6610ea3ab2c6)

If applicable, it is possible to view the outputs of tests. 
