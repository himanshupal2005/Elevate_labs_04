🔹Insight 1: LEFT JOIN helps identify customers without orders
1. Using a LEFT JOIN between customers and orders ensures that all customers are included, even if they have not placed any orders.
2. Customers with no matching records in the orders table return NULL values for order-related fields.
3. This is useful for identifying:
  Inactive customers
  Newly onboarded customers
  Customers who need engagement or follow-ups

🔹 Insight 2: WHERE clause filters data before aggregation or joins
1. The WHERE clause is used to filter rows at the earliest stage of query execution.
2. Example use cases shown:
  Filtering customers based on created_at date
  Limiting datasets before grouping or joining
3. This improves:
  Query accuracy
  Performance
  Relevance of results (e.g., recent customers only)

🔹 Insight 3: Subqueries with WHERE + HAVING enable advanced customer segmentation
1. Combining WHERE with subqueries and HAVING allows filtering based on aggregated conditions.
2. Examples demonstrated:
  Customers whose total spend is above average
  Customers with more than one order
3. This approach is powerful for:
  Identifying high-value customers
  Finding repeat buyers

Performing cohort and behavioral analysis
