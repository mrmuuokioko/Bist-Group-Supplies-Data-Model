Bist Group Supplies Data Model
Data Modeling Standards
Language
English
Naming Conventions
snake_case for column names
all lowercase, joined with _
Capitalize each word for text values
Tables
fact_
Fact tables e.g. fact_sales
dim_
Dimension tables e.g. dim_customers
Keys
_id
They come from the data source e.g. customer_id
_key
Surrogate keys
They are created from the model e.g. customer_key
Date Format
yyyy-mm-dd

Power Query
Group the data into the following folders;
01_stage
Contains all the data from the source
02_dimensions
Contains all the dimension tables created from the stage
03_facts
Contains all the fact tables that are built from the stage
04_support
Contains helper tables that are neither fact or dimensions e.g. security data
The dimension loop
These are the same three moves for every dimension;
•	Collect all the tables that represent one entity e.g. customer
•	Combine them into one dimension
•	Clean it into the model standards e.g. naming conventions
dim_customer
Identify all the tables that are related to the entity customer. They are CUST_MASTER, customer_contacts, user_details, cities, regions, and Address.
The CUST_MASTER is the master table for the customer dimension. Remove the last row since it contains dummy information from the source system to get 60 customers.
Create a reference table in 01_stage and move it to 02_dimensions. Name it dim_customer.
Merge customer_contacts to dim_customer using the left join to retain all information from the primary table.
customer_contacts contains multiple contacts for one customer. This issue creates duplicate customer information since the two tables have different grains. The contacts are identified as either primary or not. To avoid duplicates, only use the primary contact per customer in the data model.
The user_details are also joined to the dim_customer. A naming challenge appears. dim_customer calls them customers while user_details calls them users. Go on with the name customers since it is the dominant name across the data model. Merge the two tables using the left join.
The remaining tables contain address information. Do not create an address dimension and connect it to the dim_customer. This will create a snowflake schema which you should avoid. Since the goal is to build a star schema, all the address information will go into dim_customer. Merge both the Address and cities to the dim_customer. Do not merge the regions table to the dim_customer because region information is already available.
With the full dim_customer information, do housekeeping by following the data model standards and dropping unnecessary information that is not needed in reporting.
The dropped columns are:
AddressId – Do not connect dim_customer to any address information. We have everything inside the dimension.
hash_key – This is garbage from the source system.
source_id – This is garbage from the source system.
IsPrimary – It is always going to be TRUE, so it is not needed.
After fine tuning the dim_customer, disable the original tables in 01_stage from being loaded into the data model. The structure of the dimension is as shown below.
dim_customer	
Column	Data Type
customer_id	Text
customer_name	Text
segment	Text
account_manager	Text
payment_terms	Text
contact_name	Text
email	Text
credit_limit	Fixed decimal number
phone	Text
street	Text
city	Text
region	Text

