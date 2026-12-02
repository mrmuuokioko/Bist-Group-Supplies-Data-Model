# Bist Group Supplies Data Model

## Data Modeling Standards
**Language**

English

**Naming Conventions**

snake_case for column names

all lowercase, joined with _

Capitalize each word for text values

**Tables**

fact_

Fact tables e.g., fact_sales

dim_

Dimension tables e.g., dim_customers

**Keys**

_id

They come from the data source e.g. customer_id

_key

Surrogate keys

They are created from the model e.g. customer_key

**Date Format**

yyyy-mm-dd



## Power Query

Group the data into the following folders;

**01_stage**

Contains all the data from the source

**02_dimensions**

Contains all the dimension tables created from the stage

**03_facts**

Contains all the fact tables that are built from the stage

**04_support**

Contains helper tables that are neither facts nor dimensions, e.g., security data



## The dimension loop

These are the same three moves for every dimension;
- 	Collect all the tables that represent one entity, e.g., customer

- 	Combine them into one dimension

- 	Clean it into the model standards, e.g., naming conventions


## dim_customer

Identify all tables related to the customer entity. 

They are CUST_MASTER, customer_contacts, user_details, cities, regions, and Address.

CUST_MASTER is the master table for the customer dimension. Remove the last row since it contains dummy information from the source system to get 60 customers.

Create a reference table in 01_stage and move it to 02_dimensions. Name it dim_customer.

Merge customer_contacts into dim_customer using a left join to retain all information from the primary table.

customer_contacts contains multiple contacts for one customer. This issue creates duplicate customer information since the two tables have different grains. The contacts are identified as either primary or not. To avoid duplicates, only use the primary contact per customer in the data model.

The user_details are also joined to the dim_customer. A naming challenge appears. dim_customer calls them customers, while user_details calls them users. Go with the name customers since it is the dominant name across the data model. Merge the two tables using a left join.

The remaining tables contain address information. Do not create an address dimension and connect it to the dim_customer. This will create a snowflake schema, which you should avoid. Since the goal is to build a star schema, all the address information will go into dim_customer. Merge both the Address and cities tables into dim_customer. Do not merge the regions table into dim_customer because region information is already available.

With the full dim_customer information, do housekeeping by following the data model standards and dropping unnecessary information that is not needed in reporting.

The dropped columns are:

- **AddressId** – Do not connect dim_customer to any address information. We have everything inside the dimension.
  
- **hash_key** – This is garbage from the source system.
  
- **source_id** – This is garbage from the source system.
  
- **IsPrimary** – It is always going to be TRUE, so it is not needed.
  
After modeling dim_customer, disable the original tables in 01_stage from being loaded into the data model. The structure of the dimension is as shown below.

![dim_customer](Tables/Dimension%20Tables/dim_customer.drawio)


## dim_product

The tables with product details are products and subcategories.

The products table is the master table for this dimension.

In 01_stage, create a reference to the products table. Move the reference to 02_dimensions and name it dim_product. Remove the last row of dim_product since it contains dummy data.

Merge subcategories into dim_product using a left join. The subcategories table does not have keys. It has one column with information separated by a pipe.

CategorySubcategory
electronics|phones

Split the column using the pipe as the delimiter.

In dim_product, the subcategory is stored with each first letter capitalized, while in the subcategories table the data is in lowercase. 

Standardize the data for the merge to happen. Capitalize the first letter of each word in the subcategories table to appear as shown below.

Category	Subcategory
Electronics	Phones

The product table does not have a product_id but has product_code, e.g., ELE-002

Create a surrogate key and name it product_key by adding an index column starting from 1.

Apply the data model standards to dim_product and drop the columns that are unnecessary for reporting. The dropped columns are;

- **ProductDescription** – It is a descriptive column that is not useful for visualization.

- **hash_key** – This is garbage from the source system.

- **source_id** – This is garbage from the source system.
  
The last step in this dimension is to disable the products and subcategories tables from being loaded into the data model. Below is the structure of the dimension.

dim_product	
Column	Data type
product_key	Whole number
product_code	Text
product_name	Text
brand	Text
subcategory	Text
category	Text
unit_price	Fixed decimal number
primary_supplier	Text


## Building facts
Both dim_customer and dim_product are to be built because there is a master table for each dimension. The remaining tables have event data, which qualifies them to be fact tables. If there are more dimensions in the dataset, extract them from the fact tables. Therefore, build both dimension and fact tables simultaneously.


## orders

The tables that contain order details are: ORDERS_2025, ORDERS_2026, order_line_items.

Append ORDERS_2026 to the ORDERS_2025 table as new. Name the new table orders. There are nulls in the 2026 data for the column LegacyRef. This means that the column is not available in both tables. Drop the LegacyRef column because it is not useful in reporting and contains nulls for 2026 data. The other columns in the orders table that are dropped for not being useful for analysis and reporting are: SourceFile, GiftMessage, and OrderNotes.

There are two tables that have order information, i.e., orders and order_line_items. orders table is the order header, while order_line_items is the line order. orders table contains contextual information for each order, which makes it a good candidate for dimensions. order_line_items has all the numbers, which makes it the details table for all the orders. It is going to be the core fact table for sales and orders. 

Start extracting dimensions from the orders table. Start by building a junk dimension (a small dimension that bundles several unrelated low-level flags) and then reference it back to the fact table later. Create a reference to the orders table in 01_stage. Move the referenced table to 02_dimensions and name it dim_order_flags. Do not name the table junk because there can be another junk from another event.


## dim_order_flags

In this junk, only three columns are needed. 

Remove all the other columns to keep OrderChannels, Status, and Priority. 

Remove the duplicate rows. 

Create a key for the table by adding an index column that starts from 1 and name it flag_key. 

The OrderChannels column contains numerical information. These values cannot be used for aggregation since they are IDs representing something unknown. Do not leave them like this because they can create confusion in reporting. Make them meaningful by doing data enrichment/enhancement. This is adding information to the data model that does not come from the source system. Create a new table by using the Enter Data option in Power Query. The table is shown below.

channel_code	channel_name
10	Online Store
20	Retail Partner
30	Wholesale
40	Field Sales

Store the table in 01_stage because it is an intermediate table. 

Merge the channels table into dim_order_flags using a left join. Drop the OrderChannel column to avoid confusion since channel_name is already available, and apply the data model standards. 


## fact_sales

In 01_stage, reference the order_line_items, move it to 03_facts, and apply the name fact_sales. Use this table because it has the lowest level of sales detail. 

Add header information to fact_sales by merging with the orders and dim_order_flags tables. When doing the merges, be very careful to protect the numbers. Know the total sales by heart. After doing any merge to the fact table, confirm if the total sales remain the same to avoid getting messy figures.

To get the foreign keys used to connect the fact table with the dimensions, merge the fact table with the dimensions. 

After merging with dim_product, the total sales figure changes, indicating that there is an issue with the data, which leads you to examine the dim_product table. You will discover that there are two products that have duplicate names with different IDs. 

The products are: Kitchen M006 and Audio M020. Among the two product names, retain the products that have full information and drop the ones with nulls. They are basically the last two products in the dim_product table. Filter them out using the source_id in dim_product. 

To merge dim_order_flags to fact_sales, you will need the OrderChannel column. 

Revisit the dim_order_flags to reinstate the OrderChannel that was dropped and rename it to channel_code. Do the merge to get the flag_key inside fact_sales. The table is now ready to be connected to the dimensions since the keys needed for relationships are available.

Polish the table by applying the data model standards and dropping all unnecessary columns. These are columns that do not provide analytics value, are pre-aggregated data (they might be outdated or incorrect), or are already available in the dimensions. 

The dropped columns are: ProductName, CustomerCity, RegionName, OrderChannel, Status, Priority, OrderTotal. 

Do not drop ShipToCity and BillToCity because they do not hold master information about the customer. They change according to a specific order. One customer can have different orders shipped or billed to different cities. This is event data, and it should stay in the fact table. 

Since there is a cities table in 01_stage, create a dimension that holds geographical information and call it dim_geo. Generate a surrogate key that will be used as a foreign key in fact_sales to replace the city names in ShipToCity and BillToCity. Below is the table structure for dim_geo.

dim_geo	
Column	Data type
geo_key	Whole number
city_name	Text
region_name	Text

To get the foreign key inside fact_sales, merge with dim_geo twice. First, to generate the ship_to_city_key, and the other, which is bill_to_city_key. 

After getting the keys in fact_sales, drop the ShipToCity and BillToCity columns. 

Disable the following tables from being loaded to the data model: ORDERS_2025, ORDERS_2026, order_line_items, orders, and channels. 

Rearrange the columns in fact_sales to begin with all the keys, then dates, and finally the figures.

Below is the structure of the fact_sales table.

fact_sales	
Column	Data type
line_id	Text
order_id	Text
customer_id	Whole number
product_key	Whole number
flag_key	Whole number
ship_to_city_key	Whole number
bill_to_city_key	Whole number
order_date	Date
quantity	Whole number
unit_price	Fixed decimal number
unit_cost	Fixed decimal number
discount_pct	Decimal number

Up to this point, this is what our star schema looks like.

![initial star schema](https://github.com/mrmuuokioko/Bist-Group-Supplies-Data-Model/blob/main/Data%20Model/Initial%20Star%20Schema/star_schema1.png)

