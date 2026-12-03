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

Fact tables, e.g., fact_sales

dim_

Dimension tables, e.g., dim_customers

**Keys**

_id

They come from the data source, e.g., customer_id

_key

Surrogate keys

They are created from the model, e.g., customer_key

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
  
After modeling dim_customer, disable the original tables in 01_stage from being loaded into the data model. 

The structure of the dimension is as shown below.


| dim_customer    |                      |
|-----------------|----------------------|
| **Column**          | **Data Type**            |
| customer_id     | Text                 |
| customer_name   | Text                 |
| segment         | Text                 |
| account_manager | Text                 |
| payment_terms   | Text                 |
| contact_name    | Text                 |
| email           | Text                 |
| credit_limit    | Fixed decimal number |
| phone           | Text                 |
| street          | Text                 |
| city            | Text                 |
| region          | Text                 |



## dim_product

The tables with product details are products and subcategories.

The products table is the master table for this dimension.

In 01_stage, create a reference to the products table. Move the reference to 02_dimensions and name it dim_product. Remove the last row of dim_product since it contains dummy data.

Merge subcategories into dim_product using a left join. The subcategories table does not have keys. It has one column with information separated by a pipe.

| CategorySubcategory |        |
|---------------------|--------|
| electronics         | phones |


Split the column using the pipe as the delimiter.

In dim_product, the subcategory is stored with each first letter capitalized, while in the subcategories table the data is in lowercase. 

Standardize the data for the merge to happen. Capitalize the first letter of each word in the subcategories table to appear as shown below.

| Category    | Subcategory |
|-------------|-------------|
| Electronics | Phones      |

The product table does not have a product_id but has product_code, e.g., ELE-002

Create a surrogate key and name it product_key by adding an index column starting from 1.

Apply the data model standards to dim_product and drop the columns that are unnecessary for reporting. The dropped columns are;

- **ProductDescription** – It is a descriptive column that is not useful for visualization.

- **hash_key** – This is garbage from the source system.

- **source_id** – This is garbage from the source system.
  
The last step in this dimension is to disable the products and subcategories tables from being loaded into the data model. Below is the structure of the dimension.

| dim_product      |                      |
|------------------|----------------------|
| **Column**           | **Data type**            |
| product_key      | Whole number         |
| product_code     | Text                 |
| product_name     | Text                 |
| brand            | Text                 |
| subcategory      | Text                 |
| category         | Text                 |
| unit_price       | Fixed decimal number |
| primary_supplier | Text                 |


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

| channel_code | channel_name   |
|--------------|----------------|
| 10           | Online Store   |
| 20           | Retail Partner |
| 30           | Wholesale      |
| 40           | Field Sales    |


Store the table in 01_stage because it is an intermediate table. 

Merge the channels table into dim_order_flags using a left join. Drop the OrderChannel column to avoid confusion since channel_name is already available, and apply the data model standards. 


## fact_sales

In 01_stage, reference the order_line_items, move it to 03_facts, and apply the name fact_sales. Use this table because it has the lowest level of sales detail. 

Add header information to fact_sales by merging with the orders and dim_order_flags tables. When doing the merges, be very careful to protect the numbers. Know the total sales by heart. After doing any merge to the fact table, confirm if the total sales remain the same to avoid getting messy figures.

To get the foreign keys used to connect the fact table with the dimensions, merge the fact table with the dimensions. 

After merging with dim_product, the total sales figure changes, indicating that there is an issue with the data, which leads you to examine the dim_product table. You will discover that there are two products that have duplicate names with different IDs. 

The products are: Kitchen M006 and Audio M020. Among the two product names, retain the products that have full information and drop the ones with NULLs. They are basically the last two products in the dim_product table. Filter them out using the source_id in dim_product. 

To merge dim_order_flags to fact_sales, you will need the OrderChannel column. 

Revisit dim_order_flags to reinstate the OrderChannel that was dropped and rename it to channel_code. Do the merge to get the flag_key inside fact_sales. The table is now ready to be connected to the dimensions since the keys needed for relationships are available.

Polish the table by applying the data model standards and dropping all unnecessary columns. These are columns that do not provide analytical value, are pre-aggregated data (they might be outdated or incorrect), or are already available in the dimensions. 

The dropped columns are: ProductName, CustomerCity, RegionName, OrderChannel, Status, Priority, OrderTotal. 

Do not drop ShipToCity and BillToCity because they do not hold master information about the customer. They change according to a specific order. One customer can have different orders shipped or billed to different cities. This is event data, and it should stay in the fact table. 

Since there is a cities table in 01_stage, create a dimension that holds geographical information and call it dim_geo. Generate a surrogate key that will be used as a foreign key in fact_sales to replace the city names in ShipToCity and BillToCity. Below is the table structure for dim_geo.

| dim_geo     |              |
|-------------|--------------|
| **Column**      | **Data type**    |
| geo_key     | Whole number |
| city_name   | Text         |
| region_name | Text         |


To get the foreign key inside fact_sales, merge with dim_geo twice. First, to generate the ship_to_city_key, and the other, which is bill_to_city_key. 

After getting the keys in fact_sales, drop the ShipToCity and BillToCity columns. 

Disable the following tables from being loaded into the data model: ORDERS_2025, ORDERS_2026, order_line_items, orders, and channels. 

Rearrange the columns in fact_sales to begin with all the keys, then dates, and finally the figures.

Below is the structure of the fact_sales table.

| fact_sales       |                      |
|------------------|----------------------|
| **Column**           | **Data type**            |
| line_id          | Text                 |
| order_id         | Text                 |
| customer_id      | Whole number         |
| product_key      | Whole number         |
| flag_key         | Whole number         |
| ship_to_city_key | Whole number         |
| bill_to_city_key | Whole number         |
| order_date       | Date                 |
| quantity         | Whole number         |
| unit_price       | Fixed decimal number |
| unit_cost        | Fixed decimal number |
| discount_pct     | Decimal number       |

Up to this point, this is what our star schema looks like.

![initial star schema](https://github.com/mrmuuokioko/Bist-Group-Supplies-Data-Model/blob/main/Data%20Model/Initial%20Star%20Schema/star_schema1.png)


## fact_inventory

In 01_stage, create a reference for the inventory table, move it to 03_facts, and apply the name fact_inventory. Use the first row as headers. 

In fact_inventory, the date information is stored as column names. This is not good for analysis and reporting. It needs to be stored as rows, and this is achieved by unpivoting the columns into rows. Name the attributes as months and the values as units. 

Merge the fact_inventory table with dim_products to get the product_key and replace the product_name. 

Disable the inventory table in 01_stage from being loaded to the data model.

Below is the fact_inventory table structure

| fact_inventory |              |
|----------------|--------------|
| **Column**         | **Data type**    |
| product_key    | Whole number |
| month          | Date         |
| units          | Whole number |



## dim_campaign

The CAMPAIGN LOG table in 01_stage contains both fact and dimensional information. 

Create a reference for the table, move it to 02_dimensions, and name it dim_campaign. 

Remove all other columns to remain with those that contain contextual information. The columns providing context are CampaignName, Channel, StartDate, EndDate, and Budget. Remove duplicates to get our six campaigns. 

A unique situation arises where the dimension has date information. In many scenarios, the date information is available in fact tables. 

In this situation, it is key to note that a fact or dimension is not determined by the data type of columns but rather what the columns represent. 

In this dimension, the date information does not describe a transaction or an event, but it provides more context to the campaign. The number value here, which is Budget, is a fixed value that represents how big our budget is for the campaign. 

The table does not have an ID. Create one by inserting an index column starting from 1 and name it campaign_key. 

Apply the data model standards to the dimension. 

Below is the table structure. 

| dim_campaign  |                      |
|---------------|----------------------|
| **Column**        | **Data Type**            |
| campaign_key  | Whole number         |
| campaign_name | Text                 |
| channel       | Text                 |
| start_date    | Date                 |
| end_date      | Date                 |
| budget        | Fixed decimal number |


## fact_campaign

In 01_stage, create a reference for the CAMPAIGN LOG table and move the reference to 03_facts. Name it fact_campaign_spend. 

The table does not have IDs. Do a lookup to get the campaign_key. Merge fact_campaign_spend with dim_campaign to get the campaign_key. 

Drop all columns containing contextual data and apply the data model standards to remain with the following table.

| fact_campaign |                      |
|---------------|----------------------|
| **Column**        | **Data Type**            |
| campaign_key  | Whole number         |
| date          | Date                 |
| impressions   | Whole number         |
| clicks        | Whole number         |
| spend         | Fixed decimal number |


## fact_promoted_campaign

Create a reference for campaign_skus in 01_stage and move it to 03_facts. 

Use the first row as headers. 

In this table, each campaign is associated with a list of product codes which are stored as a single row. Do not use this storage system for reporting; hence, you have to explode the rows. You achieve this by using the Split Column by Delimiter function. In this scenario, you want more rows of data and not columns. The delimiter is a comma. In the advanced options, choose to split by rows. Each product code is now a new row. Apply the TRIM function to the column to remove empty spaces within the rows. 

To get IDs for the table, do a lookup by merging it with dim_campaign to get the campaign_key. This ID will replace the CampaignName column. 

To get the product_key, we do another merge with dim_product and drop the PromotedSkus column. 

Remove the last row since DSC-001 is not available in dim_product data. 

Rename the table to fact_promoted_campaign. 

The table looks as shown below after applying the data model standards.

| fact_promoted_campaign |              |
|------------------------|--------------|
| **Column**                 | **Data type**    |
| campaign_key           | Whole number |
| product_key            | Whole number |


This is a unique table in the data model. It contains only keys and can be used as a bridge table. This kind of table is known as a factless fact. 

A factless fact table contains a lot of keys and even dates but does not contain numbers(measures) that can be aggregated. It is used to track whether something happened or not. 

Disable the CAMPAIGN LOG and campaign_skus tables in 01_stage from being loaded to the data model.


## fact_order_process

To come up with this fact table, first understand the process it takes to place an order.

In 01_stage, the tables that are involved in this event process are: orders, shipments, INVOICES, and payments. 

Each table has a date and a number showing the total sales for that order. The main trigger for this event process is the orders table. Instead of having many fact tables that contain similar data, combine them into one. 

For instance, the total sales for each order are the same across all the tables. Since the orders table is the main table for this event process, you only need to get the dates from the other tables. It is the only data that is not available in the orders table. This kind of fact table with milestone dates showing each step in the event process is called an accumulating snapshot fact. 

To build this event process, start with the spine, which is the orders table in 01_stage. 

Create a reference for the orders table, move the reference to 03_facts, and apply the name fact_order_process. 

Drop all the columns you do not need to remain with OrderID, CustomerName, and OrderDate. 

Instead of having CustomerName, do a lookup by merging with dim_customer to get the customer_id. 

Merge the other tables into fact_order_process to get the milestone dates. You do not need an order_total column in this table because these values are already in the fact_sales table. 

In 01_stage, disable the following tables from being loaded into the data model: orders, shipments, INVOICES, and payments.

Below is the structure of the accumulating snapshot.

| fact_order_process |              |
|--------------------|--------------|
| **Columns**            | **Data type**    |
| order_id           | Text         |
| customer_id        | Whole number |
| order_date         | Date         |
| ship_date          | Date         |
| delivery_date      | Date         |
| invoice_date       | Date         |
| pay_date           | Date         |


## fact_sales_targets

In 01_stage, create a reference for the sales_targets. Move the reference to 03_facts and name it fact_sales_targets. 

Apply the data model standards to the table. 

Disable sales_target in 01_stage from being loaded into the data model. 

Below is the table structure for fact_sales_target.

| fact_sales_target |                      |
|-------------------|----------------------|
| **Columns**           | **Data type**            |
| period            | Date                 |
| target_revenue    | Fixed decimal number |



## Protect the core of your data model

Understand the business and domain.

Build only core facts and dimensions.

Build a separate model for special cases.

Protect the core data model.

Do not include everything in your data model. Adding unnecessary tables to your data model will risk breaking it. It will lead to wasted space, slower performance, and confused reports.

**exchange_rate** table has no reporting value currently. Disable it from being loaded into the data model.

**Sheet1** is a complete duplicate of the shipments table. Delete it from the data model.

**dim_order** is a one-column table for OrderID. This is a garbage table that should be deleted from the data model.


## dim_date

Create a date dimension using the CALENDARAUTO() function. 

Extract the year and month from the date columns using the following DAX measures:

	year  = YEAR(dim_date[date])
	
	month = MONTH(dim_date[date])

Below is the structure of dim_date

| dim_date |              |
|----------|--------------|
| **Columns**  | **Data type**    |
| date     | Date         |
| year     | Whole number |
| month    | Whole number |


## security_rls

In the data model, sales data is restricted by region. Each user will view only the sales of their region.

Create a reference in 01_stage for the security table. 

Move the reference to 04_support and name it security_rls. 

Use the first row of the table as the header and apply the data model standards. Disable the security table in 01_stage from being loaded into the data model.

When securing a data model, focus solely on what the requirements need. Do not try to force security on every fact table, as this will break the grain. 

In this case, the requirement is to secure sales data. 

It is advisable to connect your row-level security to a dimension. The dimension will filter the fact table, while the security table will filter the dimension. 

Therefore, connect the security_rls table to dim_customer. 

You chose the dim_customer table over dim_geo because dim_geo filters only one fact table, while dim_customer filters more than one fact table, i.e., fact_sales and fact_order_process. 

Connect the security_rls table to dim_customer by the region column. In Power Pivot, use Manage Roles to create row-level security for the data model and name it regional_access. 

The DAX expression used in this process is shown below.

[region] = LOOKUPVALUE(security_rls[region],security_rls[user_email], USERPRINCIPALNAME())

Below is the structure for the security_rls table.

| security_rls |           |
|--------------|-----------|
| **Columns**      | **Data type** |
| user_email   | Text      |
| region       | Text      |


## _measures
This is a blank table created in Power Pivot to house the measures that will be used for reporting. It is a better way to store the measures instead of having them within the fact and dimension tables.

The final bist_group_data_model is as shown below.

![data model](https://github.com/mrmuuokioko/Bist-Group-Supplies-Data-Model/blob/main/Data%20Model/Galaxy%20Schema/bist_group_supplies_data_model.png)


