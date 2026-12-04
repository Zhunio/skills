# DRY

Each business rule has one owner. DRY applies to knowledge, not to matching
lines or equal values.

## Shared knowledge has one owner

### Without it

```ts
// dashboard.ts
const isLate = daysSince(order.shippedAt) > 2;

// alerts.ts
const isLate = daysSince(order.shippedAt) >= 2;
```

The same rule was copied twice and has already drifted. The dashboard and the
alerts disagree about which orders are late.

### With it

```ts
// orders/delivery.ts
export function isLate(order: Order) {
  return daysSince(order.shippedAt) > 2;
}
```

One rule, one owner. Changing it changes every caller.

## Same value, different rules

### Without it

```ts
const LARGE_ORDER_CENTS = 5000;

const freeShipping = subtotalCents >= LARGE_ORDER_CENTS;
const needsFraudReview = subtotalCents >= LARGE_ORDER_CENTS;
```

Both thresholds are 5000 today, so they were merged. When marketing raises
free shipping to 7500, fraud review changes too, and nobody intended that.

### With it

```ts
const FREE_SHIPPING_CENTS = 5000;
const FRAUD_REVIEW_CENTS = 5000;
```

Two rules with two owners. They happen to match now, but they will change for
different reasons.
