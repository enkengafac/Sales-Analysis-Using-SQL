# Sales-Analysis-Using-SQL
This project demonstrates advanced SQL techniques including:

CTEs (Common Table Expressions)
Window Functions
Aggregations
Customer Segmentation
Revenue Analysis
Business KPI Reporting
## Key Insights
Identified top-performing product categories
Ranked monthly sales performance
Calculated customer lifetime value
Segmented customers based on revenue contribution
## Tools
SQL
Excel
Power BI
## -- Sales Performance Analysis

WITH MonthlySales AS (
    SELECT
        DATE_FORMAT(order_date, '%Y-%m') AS sales_month,
        category,
        SUM(sales_amount) AS total_sales
    FROM sales
    GROUP BY DATE_FORMAT(order_date, '%Y-%m'), category
),

RankedCategories AS (
    SELECT
        sales_month,
        category,
        total_sales,
        RANK() OVER (
            PARTITION BY sales_month
            ORDER BY total_sales DESC
        ) AS sales_rank
    FROM MonthlySales
)

SELECT
    sales_month,
    category,
    total_sales,
    sales_rank
FROM RankedCategories
WHERE sales_rank <= 3
ORDER BY sales_month, sales_rank;

## Analyzed sales and customer behavior using advanced SQL techniques including CTEs, window functions, aggregations, ranking, and customer segmentation. Generated business insights on top-performing products, revenue trends, and customer lifetime value to support data-driven decision making.
