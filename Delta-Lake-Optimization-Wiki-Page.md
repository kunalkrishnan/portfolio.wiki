# Delta Lake Optimization

Optimization techniques used in my projects.

## Partitioning

Used to improve query performance.

Example:

partitionBy("order_date")

---

## Z-Order

Used to optimize query filtering.

## Performance Optimization Techniques

| Technique | Purpose |
|--------|--------|
| Partitioning | Improve query performance |
| Z-Order | Optimize filtering |
| Caching | Speed up repeated queries |
| Repartition | Optimize data shuffling |
| Vacuum | Clean unused files |

Example:

OPTIMIZE sales ZORDER BY (customer_id)

VACUUM sales RETAIN 168 HOURS

Example:

OPTIMIZE sales ZORDER BY (customer_id)

---

## Caching

Databricks caching used for faster repeated queries.

Example:

spark.sql("CACHE TABLE sales")

---

## Repartition

Used to optimize shuffle operations.

Example:

df.repartition(200)