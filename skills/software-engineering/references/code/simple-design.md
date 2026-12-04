# Simplest adequate design

Build for current needs. Let structure appear when a real responsibility does.

## Don't extract what hides nothing

### Without it

```ts
async function placeOrder(cart: Cart) {
  const validCart = validateCart(cart);
  const order = await orders.create(validCart);
  return toResult(order);
}

function validateCart(cart: Cart) {
  if (!cart.items.length) {
    throw new Error("Cart is empty");
  }

  return cart;
}

function toResult(order: Order) {
  return { orderId: order.orderId };
}
```

### With it

```ts
async function placeOrder(cart: Cart) {
  if (!cart.items.length) {
    throw new Error("Cart is empty");
  }

  const order = await orders.create(cart);
  return { orderId: order.orderId };
}
```

Each helper had one caller and hid nothing. Extract when a helper names a real
responsibility or is shared.

## Extract when a responsibility appears

### Without it

```ts
async function placeOrder(cart: Cart) {
  const subtotalCents = sum(cart.items.map((item) => item.quantity * item.unitPriceCents));
  const discountCents = cart.coupon ? Math.round(subtotalCents * cart.coupon.rate) : 0;
  const shippingCents = subtotalCents >= 5000 ? 0 : 500;
  const totalCents = subtotalCents - discountCents + shippingCents;

  const order = await orders.create({ ...cart, totalCents });
  await receipts.send(order);
  return order;
}
```

The reader must work through the arithmetic before seeing the workflow.

### With it

```ts
async function placeOrder(cart: Cart) {
  const price = pricing.calculate(cart);
  const order = await orders.create({ ...cart, ...price });
  await receipts.send(order);
  return order;
}
```

Those four lines form one concept, price, which changes for its own reasons
(new coupons, new shipping rules). Compare "Don't extract what hides nothing":
those helpers named nothing new.

## Accept only what the operation needs

### Without it

```ts
await orders.find({ id: orderId, strategy: "default", cache: false, retries: 0 });
```

### With it

```ts
await orders.find(orderId);
```

Add options when a real caller needs them.
