# Put each responsibility with its owner

Keep related behavior together, and keep business decisions apart from storage
and transport.

## Related behavior stays together

### Without it

```ts
const order = await orders.create(cart);

const html = buildReceiptHtml(order);
const connection = await connectToEmailServer();
await sendEmail(connection, html);
```

Checkout knows how receipts are formatted and sent.

### With it

```ts
const order = await orders.create(cart);
await receipts.send(order);
```

Receipt formatting and delivery live together in `receipts`. Checkout only
requests the action.

## Business rules stay out of storage

### Without it

```ts
async function saveOrder(order: Order) {
  const shippingCents = order.subtotalCents >= 5000 ? 0 : 500;
  await database.insert("orders", { ...order, shippingCents });
}
```

Saving an order also decides its price.

### With it

```ts
const shippingCents = calculateShipping(order.subtotalCents);
await saveOrder({ ...order, shippingCents });
```

Shipping policy can change without touching storage, and storage can change
without touching policy. `calculateShipping` can stay private to the pricing
module; separating it does not require a new public helper.
