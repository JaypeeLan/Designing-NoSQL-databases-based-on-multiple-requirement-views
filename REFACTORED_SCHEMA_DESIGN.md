# Refactored NoSQL Schema Design (Analytics + High Availability)

## 1) Refactor Goals
New requirements introduced:
- Large-scale analytics on product trends and sales.
- Higher availability and partition tolerance with user growth.

## 2) Refactor Strategy
Combined strategy:
- **Sharding** for scale-out reads/writes.
- **Replication** for high availability and fault tolerance.
- **Denormalization + pre-aggregation** for fast analytics queries.

## 3) Updated Data Architecture

### Operational Store (MongoDB, Document Model)
Still used for transactional workloads:
- `users`
- `products`
- `orders`

Refactors:
- `orders` now includes analytics-friendly dimensions in each line item:
  - `category`
  - `brand`
  - `order_day` (YYYY-MM-DD)
  - `region`
- Keep product snapshot at purchase time for immutable historical analytics.

### Analytics Store (Wide-Column NoSQL, e.g., Cassandra)
Add pre-aggregated tables for heavy analytics queries:
- `sales_by_day_product`
- `sales_by_month_category`
- `top_products_by_region_day`

Data flow:
1. New/updated orders emitted from operational DB stream.
2. Stream processor updates aggregation tables incrementally.
3. Dashboards query pre-aggregated tables instead of scanning raw orders.

## 4) Refactored Schemas

### MongoDB `orders` (denormalized analytics dimensions)
```json
{
  "_id": "o_900701",
  "customer_id": "u_10293",
  "region": "US-TX",
  "items": [
    {
      "product_id": "p_5501",
      "sku": "SKU-5501",
      "name": "Running Shoes Pro",
      "category": "Footwear",
      "brand": "SprintX",
      "qty": 1,
      "unit_price": 129.99,
      "line_total": 129.99,
      "order_day": "2026-03-04"
    }
  ],
  "delivery": {
    "status": "SHIPPED"
  },
  "totals": {
    "grand_total": 148.39
  },
  "created_at": "2026-03-04T09:20:00Z",
  "updated_at": "2026-03-04T12:00:00Z"
}
```

### Cassandra `sales_by_day_product`
Partition for fast daily product trend reads:
```sql
CREATE TABLE sales_by_day_product (
  day text,
  product_id text,
  product_name text,
  category text,
  units_sold counter,
  revenue counter,
  PRIMARY KEY ((day), product_id)
);
```

### Cassandra `sales_by_month_category`
```sql
CREATE TABLE sales_by_month_category (
  month text,
  category text,
  units_sold counter,
  revenue counter,
  PRIMARY KEY ((month), category)
);
```

### Cassandra `top_products_by_region_day`
```sql
CREATE TABLE top_products_by_region_day (
  region text,
  day text,
  revenue bigint,
  product_id text,
  product_name text,
  units_sold int,
  PRIMARY KEY ((region, day), revenue, product_id)
) WITH CLUSTERING ORDER BY (revenue DESC);
```

## 5) Sharding and Replication Plan

### Sharding
- `orders` shard key: hashed `_id` (balanced high write throughput).
- `products` shard key: hashed `_id` plus secondary indexes for query patterns.
- Optional zone sharding by region for locality (reduced latency).

### Replication
- Multi-node replica set per shard (e.g., 3 voting nodes minimum).
- Cross-region replica placement for failover.
- Read preference:
  - `primary` for order status reads that require freshest data.
  - `secondaryPreferred` for catalog browsing/search.

## 6) CAP Trade-offs After Refactor
- During partitions, prioritize availability for catalog and analytics reads.
- Preserve stronger consistency on order state transitions using primary writes + majority acknowledgement.
- Analytics becomes near real-time (stream lag), not fully transactional real-time.

## 7) Resulting Query Performance Improvements
- Product trend dashboards avoid full order scans.
- Sales reports become O(1)-style partition lookups by day/month/region.
- Transactional order path remains optimized for high write TPS.
