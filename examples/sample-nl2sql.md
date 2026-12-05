
# Illustrative Natural Language-to-SQL Example

The following example uses a fictional database schema to demonstrate the purpose of an NL-to-SQL platform.

It is not an actual query or output from the original company implementation.

## Example Question

"Show the total number of customers grouped by country."

## Illustrative SQL

```sql
SELECT
    country,
    COUNT(*) AS customer_count
FROM sample_customers
GROUP BY country
ORDER BY customer_count DESC;
```

## Expected Output Structure

| Country | Customer Count |
|---|---:|
| India | 120 |
| Singapore | 85 |
| Japan | 60 |

*All example records and values are fictional.*

## Workflow

1. Receive the natural-language question.
2. Route the request through the agent workflow.
3. Generate the SQL query.
4. Validate the SQL.
5. Apply relevant query constraints.
6. Interact with the database.
7. Summarize the results.
