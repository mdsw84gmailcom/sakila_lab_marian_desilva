# Revenue over time

This page analyzes how revenue from DVD rentals changes over time.
The analysis helps identify long-term trends and potential seasonality
in customer rental behavior.

```sql revenue_over_time
SELECT
    EXTRACT(YEAR FROM rental_date) * 100
      + EXTRACT(MONTH FROM rental_date) AS year_month,
    SUM(amount) AS total_revenue
FROM sakila.rental_customer
GROUP BY year_month
ORDER BY year_month;

```

<LineChart
    data={revenue_over_time}
    x=year_month
    y=total_revenue
/>

Revenue is aggregated on a monthly level to visualize overall trends over time,
which can help identify seasonal patterns and long-term growth.

