# SQLTransformations

## Parameters: 

- `datastore_config_file` (str) :  The file pathway to the datastore_config_file. 

## Explanation
This class contains the following methods 

- [connect_to_database](#connect_to_database)
- [alter_and_update](#alter_and_update)

And a function outside of the class called [perform_database_operations](#perform_database_operations)

Upon intialisation, the class creates an instance of the [DatabaseConnector()](https://github.com/WayneRose-95/MultiRelational_Database/wiki/DatabaseConnector()) class called self.connector. 

It also calls the 
[initialise_database_connection](https://github.com/WayneRose-95/MultiRelational_Database/wiki/DatabaseConnector()#initialise_database_connection) method from the 
[DatabaseConnector()](https://github.com/WayneRose-95/MultiRelational_Database/wiki/DatabaseConnector()) class 

## Example Usage 
```
sql = SQLAlterations("datastore_config.yaml") 
```

# connect_to_database
Parameters 

None 

This method aims to connect to the database using sqlalchemy's 
[create_engine](https://docs.sqlalchemy.org/en/20/core/engines.html#sqlalchemy.create_engine) function. 

If the method is succesful, please refer to the 
[initialise_database_connection](https://github.com/WayneRose-95/MultiRelational_Database/wiki/DatabaseConnector()#initialise_database_connection) method documentation. 


# alter_and_update

## Parameters 

- `sql_file_path` (str) :  The file pathway to the sql_file 

## Explanation 

This method executes SQL statements from the sql_file_path variable. 

Upon execution, the method will open a sql_session using sqlalchemy's [sessionmaker](https://docs.sqlalchemy.org/en/20/orm/session_api.html#sqlalchemy.orm.sessionmaker) class. 

Afterwards, the method will open the sql file from the file pathway, and read it in as a variable. 
It will then execute the sql statement against the datastore. 

If the sql statement fails to run, an exception will be raised. 

At the end of the method, the session will be closed. 

## Example Usage 

```
 sql = SQLAlterations(target_datastore_config_file_name)
 sql.connect_to_database()
 sql.alter_and_update('example_statement.sql') 

```

# perform_database_operations

## Parameters 

target_datastore_config_file_name (str) : The file pathway to the credentials of the configured datastore. 

## Explanation 

This function creates an instance of the SQLAlterations class, and then runs, connects to the database, then runs the alter_and_update methods against various sql scripts. 

It is responsible for the automation of creating the STAR Schema for the database by calling the following SQL Scripts 
in order. 

- alter_table_schema.sql
- column_additions.sql
- add_weight_class_column_script.sql
- alter_dim_product_details_table_schema.sql
- add_primary_keys.sql
- orders_table_FK_constraints.sql 
- dim_currency_FK_constraint.sql 
- update_dim_currency_table_foreign_keys.sql

This function is imported into main.py to run the full ETL process. 