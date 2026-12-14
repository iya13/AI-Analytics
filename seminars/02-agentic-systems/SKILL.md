# Skill: shop data analysis

## When to use
Any question about shop metrics: orders, revenue, users, conversion, experiments.

## Workflow
1. Check the semantic layer first: call `semantic_layer`. If the metric is defined there, compute it strictly by that definition.
2. If the metric is not there, inspect the schema with `describe_tables` and build the query yourself, applying the standard filters below.
3. Run the query, sanity-check the order of magnitude and that the period is complete.
4. End the answer with the line `ANSWER: <number>` with no units and no thousands separators.

## Tables and grain
- `orders` — one row per order. `order_items` — one row per line item, join it only when you need the product category.
- `events` — funnel log: view, add_to_cart, checkout_start, purchase. One row per event.
- `sessions` — one row per session, `utm_source` holds the traffic source.
- `daily_metrics` — a data mart already computed with the correct definitions. Good for cross-checking.

## Join keys
`orders.user_id = users.user_id`, `order_items.order_id = orders.order_id`,
`events.session_id = sessions.session_id`, `order_items.product_id = products.product_id`.

## Pitfalls
- Test accounts: `users.is_test = true`. Always exclude them.
- Order statuses: only `paid` and `refunded` count as sales. `created` and `cancelled` are not revenue. This applies to counting orders as well, unless the question explicitly asks about cancelled or unfinished orders.
- Dates: filter by `created_at`, which is in UTC. `paid_at` is stored in local time with a +3 hour offset and must not be used for periods.
- `gross_amount` is the amount before discount; revenue is `net_amount`.
- `events` contains duplicates from tracker retries, so always use `DISTINCT` on session_id or user_id.
- An "active user" in this company means a user who made a purchase, not one who merely visited.

## How to answer
Briefly: the number, the period, the metric definition and the source. The last line is always `ANSWER: <number>`.
