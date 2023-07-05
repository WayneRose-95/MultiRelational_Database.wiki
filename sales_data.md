Information on sales_data database

# data_model 
Below is the current data model of the sales_data database 
![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/81ac68b0-2f2d-4fde-b8d3-dde7a34fad5e)

# SQL Scripts 

Main SQL Scripts used in Automation Process. These scripts are called in the order listed below.


| SQL Script                              | Directory | 
| :-------------------------------------:| :-------: | 
| alter_table_schema.sql                  |    DDL    |
| column_additions.sql                    |    DDL    |
| add_weight_class_column_script.sql      |    DML    |
| alter_dim_product_details_table_schema.sql |   DDL   |
| add_primary_keys.sql                    |    DDL    |
| orders_table_FK_constraints.sql         |    DDL    |
| update_orders_table_foreign_keys.sql    |    DML    |
| dim_currency_FK_constraint.sql          |    DML    |
| update_dim_currency_table_foreign_keys.sql |   DML   |



# alter_table_schema.sql 

Alters the schema of the loaded tables into the datastore. 

# column_additions.sql 

Adds additional columns the tables post load into the datastore. 
Currently, this is set to be adjusted in a future update. 

# add_weight_class_column_script.sql 
Uses SQL's CASE statement to populate the weight_class script with data. 
This is set using the following logic. 
``` 
UPDATE dim_product_details
SET weight_class = 
  CASE
    WHEN weight < 2 THEN 'Light'
    WHEN weight >= 2 AND weight < 40 THEN 'Mid_Sized'
    WHEN weight >= 40 AND weight < 140 THEN 'Heavy'
    WHEN weight >= 140 THEN 'Truck_Required'
    ELSE 'Unknown' -- Optional, if there are any unexpected values
  END;
```

# alter dim_product_details_table_schema.sql 

Alters the schema for the dim_product _details table after the column additions and the logic 
for the weight_class has populated the column inside the dim_product_details table. 

# add_primary_keys.sql 

Adds primary keys to each of the tables. 
Each table's primary key is to set below 

| Table | Primary Key | 
| :-----: | :-----------: | 
| orders_table | order_key| 
| dim_users | user_key | 
| dim_product_details | product_key | 
| dim_date_times | time_key | 
| dim_currency | currency_key | 
| dim_currency_conversion | currency_conversion_key | 
| dim_store_details | store_key | 
| dim_card_details | card_key | 

# orders_table_FK_constraints.sql 

Adds foreign key constraints to the orders_table to allow for joins between 
the dimensions and the fact table. 

# update_orders_table_foreign_keys.sql

Maps the primary keys in the dimension tables to each of their corresponding records inside the orders_table. This populates the foreign key column. 

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/ed9e1230-026c-4cf5-9559-b2a046098a12)


# dim_currency_FK_constraint.sql

Similar to the orders_table_FK_constraints.sql script, but it is used solely for dim_currency. 

# update_dim_currency_table_foreign_keys.sql

Similar to the update_orders_table_foreign_keys.sql script. 
