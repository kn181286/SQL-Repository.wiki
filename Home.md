**Renamed a column of table:- retail to make it more meaningful**

EXEC sp_rename 
'retail.quantiy', 'quantity', 'COLUMN';

**Checked for Null values in all the Columns**

select * from retail
where 
transactions_id is null
or sale_date is null
or sale_time is null
or customer_id is null
or gender is null
or age is null
or category is null
or quantity is null
or price_per_unit is null
or cogs is null
or total_sale is null;

**Deleted Null values recrords from all the columns**

delete from retail where 
transactions_id is null
or sale_date is null
or sale_time is null
or customer_id is null
or gender is null
or age is null
or category is null
or quantity is null
or price_per_unit is null
or cogs is null
or total_sale is null;

**Earlier total records were 2000, after deleting Null records, total records are**

select count(*) from retail; - 1987
The table had 13 records having null values;

**Unique customers in Retail transaction**

select count(distinct(customer_id)) from retail;  --155

**Unique Categories in Retail transaction**

select count(distinct(category)) from retail;  --3

**Count of Gender classified by Male vs Female**

select gender, count(gender)
from retail group by gender;   
[Gender Count](https://github.com/user-attachments/assets/7cd00a3b-650e-47bc-84d3-c82c925db839)
