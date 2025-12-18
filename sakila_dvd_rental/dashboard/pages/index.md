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