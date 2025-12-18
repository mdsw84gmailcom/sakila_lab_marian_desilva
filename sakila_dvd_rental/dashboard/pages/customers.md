# Top customers by Revenue

This page highlights the customers who generate the highest total revenue.
These insights can support customer segmentation, loyalty programs,
and targeted marketing efforts.

```sql top_customers
SELECT
    customer,
    SUM(amount) AS total_amount
FROM sakila.rental_customer
GROUP BY customer_id, customer
ORDER BY total_amount DESC
LIMIT 10;
```
<BarChart
    data={top_customers}
    title="Top customers by total revenue"
    x=customer
    y=total_amount
    swapXY=true
/>