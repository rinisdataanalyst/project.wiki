Welcome to the project wiki!


SELECT region_name,r.region_id, count(distinct customer_id)
FROM [data bank].[dbo].[customer_nodes] c
join [data bank].[dbo].[regions] r
on c.region_id = r.region_id
group by r.region_id, region_name

#How many customers are allocatedto each region?
SELECT *
FROM [data bank].[dbo].[customer_nodes] 


SELECT avg(datediff(day, start_date, end_date))
FROM [data bank].[dbo].[customer_nodes] 
where end_date NOT LIKE '%9999%'
#it takes 14 days for customer nodes


#What is the median, 80th and 95th percentile for this same reallocation days metric for each region?
with cte as ( 
SELECT c.customer_id, r.region_name, r.region_id, datediff(day, start_date, end_date) as reallocation_date
FROM [data bank].[dbo].[customer_nodes] c
join [data bank].[dbo].[regions] r
on c.region_id = r.region_id
where end_date NOT LIKE '%9999%')

Select 
distinct region_id, 
PERCENTILE_CONT(0.5) within group(order by reallocation_date) over (partition by region_name) as median,
PERCENTILE_cont(0.8) within group(order by reallocation_date) over (partition by region_name) as the80th_percentile,
PERCENTILE_cont(0.95) within group(order by reallocation_date) over (partition by region_name) as the95th_percentile
FROM cte
order by region_id














