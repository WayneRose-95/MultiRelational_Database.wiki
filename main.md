This python script is responsible for running the project. 

The script reads in a configuration file `main_config.yaml` into the script to create the tables and schema. 

Before running `main.py`, ensure the following things are done: 

- Ensure that you are inside the `database_scripts` directory before running the main script. 
- Ensure that the `main_config.yaml` file is present. 


This script uses functions based on the classes `DatabaseConnector`, `DataExtractor`, `DataCleaning` and `CurrencyExtractor`. 

- user_data_pipeline()
- store_data_pipeline()
- product_details_pipeline()
- card_details_pipeline() 
- time_events_pipeline() 
- orders_table_pipeline()
- currency_data_pipeline() 
- currency_conversion_pipeline() 
- alter_and_update_database()

