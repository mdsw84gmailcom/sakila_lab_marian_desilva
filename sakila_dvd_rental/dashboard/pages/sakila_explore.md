# Sakila Management Dashboard

## Executive KPI Overview

```sql kpi_summary
SELECT
    COUNT(DISTINCT customer_id) AS total_customers,
    COUNT(*) AS total_rentals,
    SUM(amount) AS total_revenue,
    ROUND(AVG(amount), 2) AS avg_payment
FROM sakila.rental_customer;
```
## Revenue over time
```sql revenue_over_time
SELECT
    DATE_TRUNC('month', rental_date) AS month,
    SUM(amount) AS total_revenue
FROM sakila.rental_customer
GROUP BY month
ORDER BY month;
```

ORDER BY month;
<LineChart 
    data={revenue_over_time} 
    x=month 
    y=total_revenue 
    />

## Top customers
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