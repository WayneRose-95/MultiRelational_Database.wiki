# Current Roadmap 

Below is a roadmap for future implementations

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/8fed1601-97f1-4e47-8ca7-d0ae17056a0a)

# 1. Wiki and Documentation 

The completion of the README file and the Wiki will allow users to understand how the project works including: 

- A general overview of the code structure and architecture
- How to run the project 
- Its use cases 
- Troubleshooting errors 

# 2. ETL Order Adjustments 

Currently a high level process of the ETL is conducted as follows: 

- Data is extracted from source systems 
- Data is transformed using Pandas 
- Land tables are created 
- Dimensions and Fact Tables are created separately from Land tables 
- Tables are loaded into the Datastore 
- After loading the tables, SQL scripts are then used to set the schema for the tables, add additional columns and build the STAR Schema model 

The proposed change to the process is as follows: 

- Create the database if it does not exist
- Create all tables within the datastore as empty tables with set schema already in place.
- Data is extracted from source systems 
- Data is transformed using Pandas
- Cleaned data is uploaded to the datastore as land_tables
- land_tables are read into a Pandas DataFrame from the datastore 
- The land_tables are then used to create the facts and dimensions tables 
- After loading the facts and dimensions tables, the SQL scripts will only be used to build the STAR Schema model 

# 3 Addition of CTRL Tables 

The addition of control (CTRL) tables within the data warehouse will allow users to track what ETL jobs have run and their respective statuses. 

This provides numerous advantages including: 

- Development of a recovery strategy in case the ETL process fails 
- The ability to track the elapsed time of each ETL job to allow for debugging and potential performance improvements 
- Showing the number of records processed during each step of the ETL process. 

The proposed idea is to create two tables 

- CTRL_Load_Management 
- CTRL_Load_Step 

These tables will contain the following columns: 

## CTRL_Load_Management Columns 

- Load_id PRIMARY KEY BIGINT
- Job_Name VARCHAR(100) 
- Start Time DateTime with Timestamp
- End Time DateTime with Timestamp  
- Status VARCHAR 20 

Where the Status column will be a dynamic value consisting of the following words 
- **NULL** for if the process has not started 
- **Runnning** for if the process is running 
- **Success** for if the process has completed successfully 
- **Failed** for if the process has failed

## CTRL_Load_Step columns 
- Load_id 
- Load_Step VARCHAR(100) 
- Start Time DateTime with Timestamp
- End Time DateTime with Timestamp 
- Number_of_Records INT
- Step INT  
- Status VARCHAR(20) 

Where the Status column will be a dynamic value consisting of the following words 
- **NULL** for if the process has not started 
- **Runnning** for if the process is running 
- **Success** for if the process has completed successfully 
- **Failed** for if the process has failed

The Step column will be an Integer value which goes from 0 to 100. This value will increment in values of 10 and 5

## Explanation of CTRL Tables
 
CTRL_Load_Management will show a high level breakdown of all of the main ETL jobs run. 
These will be differentiated by a load_id which will act as the primary key of the table 

Secondly, another control table is to be created called CTRL_Load_Step. 

This table will be used to break down the steps of the ETL jobs for each load_id of the CTRL_Load_Management table

An example of these tables are detailed below 

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/04fdcf4e-4397-4a1b-a8c5-b3ce4fc3fb06)

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/c4a1b76e-3b68-4491-b155-e7e25123b046)

# 4. Implementation of Slowly Changing Dimensions 

Slowly changing dimensions are dimensions which change overtime. 

A brief explanation of this concept can be found here: 

[SCD - Slowly Changing Dimension in Data Warehouse](https://www.youtube.com/watch?v=vOYSVTSYvW8&pp=ygUac2xvd2x5IGNoYW5naW5nIGRpbWVuc2lvbnM%3D)

This will be useful to implement for when current values within the table change. 

For instance a user could change their legal name or a product could change its weight. 

These values will need to be updated within the warehouse accordingly, and this can be done without dropping and recreating the table. 

There are three types of slowly changing dimensions. 
- Type 1 : Overwrite 
- Type 2 : Preserve the history
- Type 3 : Preserve partial history 

For this case, a type 1 SCD is not preferred as keeping the history will be good for comparative reporting

A type 3 SCD is not favoured as it preserves limited history, and will create issues with scaling the data. 

Therefore, a type 2 SCD is favoured as it keeps the history, and works with the use case. 

An example of a type 2 SCD is shown below. 

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/ffeace08-4122-480d-ab60-2e90a6c9ef03)


# 5. Further Ingestion of new data 

Currently, the data ingested into the warehouse is static, and does not change with time. 

After implementing the above changes, ingestion of new data from the source systems will be tested to test the efficiency, and stability of the warehouse. 