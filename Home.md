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
   
![Image](https://github.com/user-attachments/assets/ff05a742-20aa-46b8-a13f-6c907a6e604b)

**Total Amount spent by both gender on purchasing**

select gender, SUM(total_sale) total_sales
from retail
group by gender;

![Image](https://github.com/user-attachments/assets/2af21755-3af2-42ae-9d54-4f586d04375d)

**Total Amount spent by both gender on different categories on purchasing**

Select Gender, Category, sum(amount) Amount
Group by gender, category;

![Image](https://github.com/user-attachments/assets/f6d57fd2-dd29-4143-8837-e4017a1af9c3)


