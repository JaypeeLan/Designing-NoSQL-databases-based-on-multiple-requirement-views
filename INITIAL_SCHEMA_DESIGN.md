# Initial NoSQL Schema Design (E-commerce)

## 1) Key Entities
- `users`
- `products`
- `orders`

## 2) Chosen NoSQL Model
Primary model: **Document database (MongoDB)**.

Why this model:
- Flexible schema for product attributes (sizes, colors, variants).
- Natural fit for nested order line items.
- Strong indexing and full-text search support for catalog queries.
- Horizontal scaling through sharding for high TPS.

## 3) Collections and Sample Documents

### `users`
```json
{
  "_id": "u_10293",
  "email": "ada@example.com",
  "name": "Ada N.",
  "phone": "+1-555-2100",
  "addresses": [
    {
      "address_id": "addr_1",
      "line1": "12 Lake St",
      "city": "Austin",
      "state": "TX",
      "zip": "78701",
      "country": "US"
    }
  ],
  "created_at": "2026-03-04T09:00:00Z"
}
```

### `products`
```json
{
  "_id": "p_5501",
  "sku": "SKU-5501",
  "name": "Running Shoes Pro",
  "description": "Lightweight shoes for daily training",
  "category": "Footwear",
  "brand": "SprintX",
  "price": 129.99,
  "currency": "USD",
  "attributes": {
    "color": ["Black", "Blue"],
    "sizes": [8, 9, 10, 11]
  },
  "inventory": {
    "available_qty": 430,
    "warehouse_id": "wh_us_central"
  },
  "rating_avg": 4.6,
  "tags": ["running", "sports", "lightweight"],
  "updated_at": "2026-03-04T09:10:00Z"
}
```

### `orders`
```json
{
  "_id": "o_900701",
  "customer_id": "u_10293",
  "customer_snapshot": {
    "name": "Ada N.",
    "email": "ada@example.com"
  },
  "items": [
    {
      "product_id": "p_5501",
      "sku": "SKU-5501",
      "name": "Running Shoes Pro",
      "unit_price": 129.99,
      "qty": 1,
      "line_total": 129.99
    }
  ],
  "totals": {
    "subtotal": 129.99,
    "shipping": 8.0,
    "tax": 10.4,
    "grand_total": 148.39
  },
  "delivery": {
    "status": "PROCESSING",
    "carrier": null,
    "tracking_no": null,
    "address": {
      "line1": "12 Lake St",
      "city": "Austin",
      "state": "TX",
      "zip": "78701",
      "country": "US"
    }
  },
  "payment_status": "PAID",
  "created_at": "2026-03-04T09:20:00Z",
  "updated_at": "2026-03-04T09:20:00Z"
}
```

## 4) Relationships and Query-Driven Indexes
Relationships:
- `orders.customer_id -> users._id` (reference)
- `orders.items[].product_id -> products._id` (embedded item snapshot + product reference)

Indexes:
- `users`: unique index on `email`
- `products`: unique index on `sku`
- `products`: text index on `name`, `description`, `tags` (catalog search)
- `products`: compound index on `(category, price, rating_avg)`
- `orders`: index on `(customer_id, created_at desc)` for customer order history
- `orders`: index on `delivery.status` for fulfillment dashboards
- `orders`: index on `created_at` for recent-order reads

## 5) Scalability and Consistency
- **Write throughput**: order writes are append-heavy and stored in one document per order, reducing cross-document joins.
- **Consistency**:
  - Use strong consistency (`writeConcern: majority`) for order creation and delivery status updates.
  - Use eventual consistency for product browse/search replicas to maximize read throughput.
- **Scale target (thousands TPS)**:
  - Start with replica sets and shard-ready keys.
  - Keep order documents bounded (no unbounded arrays except small status-history if used).

## 6) Example Query Patterns Supported
- Search products by keyword and filter by category/price.
- Fetch product details by `sku` or `_id`.
- Create order with embedded purchased-item snapshot.
- Get all orders for a customer sorted by newest.
- Update order delivery status quickly by order ID.
