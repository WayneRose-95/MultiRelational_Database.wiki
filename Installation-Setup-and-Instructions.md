This section contains instructions on how to set up the environment needed to run the dependencies for this project. 

Please follow the steps in the order, which they are listed. 

# Prerequisites 
The environment of this project consists of the following main components 

- Windows 10 or 11 Operating System
- Anaconda or Miniconda
- An IDE of your choice e.g. VSCode 
- PostgreSQL 13+ 
- Java 8+ 
- AWS CLI 
- An IAM User on AWS with `S3::GetObject` Permissions


Please ensure that each of these components are installed before starting. 

# Prerequisite Installation Tutorials 
For reference, here are some links to tutorials to get you started. 

## VSCode Installation Tutorial for Windows 10/11 

[![IMAGE ALT TEXT](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/35f52a59-8c7c-4853-ac53-8b5e2f6f2807)](https://www.youtube.com/watch?v=JPZsB_6yHVo "VSCode Installation Tutorial")

## Anaconda for Windows 

NOTE: IF this installation does not work, you may install miniconda instead. Details are listed below. 

[![IMAGE ALT TEXT](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/ba8ef05b-668c-434d-84ad-5c322fccc47f)](https://www.youtube.com/watch?v=6IhGgbVKg2w&pp=ygUiY29uZGEgaW5zdGFsbGF0aW9uIHdpbmRvd3MgMTAgLyAxMQ%3D%3D "Anaconda Installation Tutorial")

## Miniconda for Windows 
NOTE: If anaconda is already installed, skip this tutorial 

[![IMAGE ALT TEXT](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/63bb9d68-cf5e-410b-b58f-cd5529043456)](https://www.youtube.com/watch?v=XCvgyvBFjyM&pp=ygUmbWluaWNvbmRhIGluc3RhbGxhdGlvbiB3aW5kb3dzIDEwIC8gMTE%3D "Miniconda for Windows Tutorial")

## PGAdmin4 Windows
PGAdmin4 Installation Tutorial 

[![IMAGE ALT TEXT](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/57f8164b-496f-461d-974a-e93bf07c876e)](https://www.youtube.com/watch?v=yF8TezYsk5M&pp=ygUlcGdhZG1pbjQgaW5zdGFsbGF0aW9uIHdpbmRvd3MgMTAgLyAxMQ%3D%3D "PGAdmin 4 Tutorial")

## Java 8 Installation for Windows 
[![IMAGE ALT TEXT](https://github.com/user-attachments/assets/ae8b7143-b72b-4c83-b538-fda2e7f38079)](https://www.youtube.com/watch?v=Qtua8t20dA4&pp=ygUXaW5zdGFsbCBqYXZhIDggd2luZG93cyA%3D "Java 8 Installation")

## AWS CLI Installation for Windows 

[![IMAGE ALT TEXT](https://github.com/user-attachments/assets/69182ef5-17ae-4869-a465-2304606fe6a0)](https://www.youtube.com/watch?v=jCHOsMPbcV0&pp=ygUYaW5zdGFsbCBBV1MgQ0xJIHdpbmRvd3Mg "AWS CLI Installation")

# Clone The Repository 

Navigate to the url for the repository. 
In the next window, click on the green code button. 
Ensure that HTTPS is highlighted, then click on the button next to the link to copy the url to the repository

![image](https://github.com/WayneRose-95/MultiRelational_Database/assets/89411656/fd2f2092-612e-4549-b276-c33e81fbf84d)

Using the url, run the following inside an open VSCode window 

````
git clone https://github.com/WayneRose-95/MultiRelational_Database.git
````

## Creating the environment using conda create 
In the terminal, run the following command 

````
conda create --name <env_name> --file requirements.txt

````

Where <env_name> is the name of your environment. 

Example usage 

````
conda create --name database_env --file requirements.txt

````

# Creating Configuration Files 

Within the credentials directory, create the following two files: 

- db_creds.yaml 
- sales_data_creds.yaml 

Using the template files, copy the .yaml layout for both of the files into the created files. 
Then fill in your database credentials. 

`**NOTE**`: The `db_creds.yaml` file is a sensitive file, and is available upon request. 

# Running the Project 


Inside the `sales_data_creds.yaml` file, fill in credentials for the database user, their password, and the name of the database. 

`NOTE`: If the database has not been created on the `Postgres` server, it will be created automatically before loading the data. 

Next, change directory to the database_scripts directory. 

Then run 

````
python main.py
````

Open `PGAdmin4`, and refresh your created database. 

You should see a list of tables created. 

Right click onto the database, then click `Generate ERD Diagram`. 

You should see the following diagram or something similar.  

![image](https://github.com/user-attachments/assets/065908dd-a9b9-42de-b372-0a11582fe883)
