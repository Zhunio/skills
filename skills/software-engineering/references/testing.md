# Testing examples

These fictional examples express preferences for readable acceptance and
workflow tests. Use the application's actual public operations rather than
inventing stages to imitate the examples.

Apply [visual grouping](implementation.md#visual-grouping) to test setup,
public operations, expectations and cleanup.

## Test public behavior at its owner

Exercise public operations and observable results. Exercise private helpers
through those operations, keeping implementation refactors free to change them.
Put detailed module assertions in the module's tests; coordinator workflow tests
should verify coordination outcomes such as selection, ownership and order,
rather than duplicate the module's mechanics.

## Show the workflow, not the plumbing

**Keep business operations visible. Move technical mechanics behind those operations.**

### Without it

```ts
it("should total two notebooks", async () => {
  const rows = await database.query(
    "SELECT * FROM cart_items WHERE cart_id = ?",
    [cartId],
  );

  const items = rows.map((row) => ({
    productId: row.product_id,
    quantity: Number(row.quantity),
    unitPriceCents: Number(row.unit_price_cents),
  }));

  const subtotalCents = items.reduce(
    (total, item) => total + item.quantity * item.unitPriceCents,
    0,
  );

  const id = crypto.randomUUID();
  await database.insert("orders", { id, subtotalCents });
  const order = await database.find("orders", id);

  assert.equal(order.subtotalCents, 1000);
});
```

The test is crowded with SQL, field conversion, arithmetic and ID generation.
It also assembles the behavior itself instead of exercising the application's
checkout workflow.

### With it

```ts
it("should total two notebooks", async (t) => {
  const shop = await createTestShop();
  t.after(() => shop.close());

  const cartId = await shop.carts.create({
    items: [
      { productId: "notebook", quantity: 2, unitPriceCents: 500 },
    ],
  });

  const cart = await shop.checkout.loadCart(cartId);
  const pricedCart = shop.checkout.priceCart(cart);
  const order = await shop.checkout.placeOrder(pricedCart);

  assert.equal(order.subtotalCents, 1000);
});
```

### Why it matters

The test shows **the example → the public workflow → the expected result**.

Technical details still exist inside the implementation. They no longer crowd
the test or force it to reconstruct the application.

`createTestShop()` may hide isolated infrastructure setup. The test still owns
its input, scenario, expectations and cleanup registration.

**Hide plumbing—not everything inside `runScenario("two-notebooks")`.**

## Keep expectations visible

**State what correct means directly in the test.**

### Without it

```ts
assertOrderMatchesExpected(order, expectedOrder);
```

The reader must find the expected data and open the helper to understand the
assertion.

### With it

```ts
assert.equal(order.subtotalCents, 1000);
assert.equal(order.status, "placed");
```

### Why it matters

The expected behavior is visible: **the subtotal is 1000 cents and the order is
placed.**

Helpers may hide setup mechanics. They should not hide the business expectation.

## Compare only relevant fields

**Select the actual fields you care about, then compare them with explicit expectations.**

### Without it

```ts
assert.deepEqual(order.items, expectedItems);
```

It is unclear which fields matter, and the expected values live elsewhere.

### With it

```ts
assert.deepEqual(
  order.items.map((item) => ({
    productId: item.productId,
    quantity: item.quantity,
  })),
  [
    { productId: "notebook", quantity: 2 },
    { productId: "pen", quantity: 1 },
  ],
);
```

### Why it matters

The test visibly checks **which products were ordered and their quantities**,
without depending on unrelated fields such as timestamps or internal IDs.

Missing or extra items also fail the comparison.

Normalize ordering when it is irrelevant. Preserve it when order is part of the
behavior under test.

## Make the suite structure visible

**Declare each behavior explicitly so readers can scan the suite.**

### Without it

```ts
for (const example of cases) {
  it(example.name, () => runScenario(example));
}
```

The reader must find the case table and scenario runner to discover what is
tested.

### With it

```ts
describe("free shipping", () => {
  it("should charge shipping below the threshold", async () => {
    // Setup → public workflow → explicit expectation.
  });

  it("should waive shipping at the threshold", async () => {
    // Setup → public workflow → explicit expectation.
  });
});
```

### Why it matters

The suite names its behaviors directly.

This preference applies to these workflow tests. Parameterized tests can still
be useful when a table makes a pure calculation or compatibility matrix easier
to understand.

## Match the claim to the evidence

**Checking one warehouse does not establish stock across all warehouses.**

### Without it

```ts
it("should confirm notebooks are sold out everywhere", async () => {
  const stock = await northWarehouse.getStock("notebook");

  assert.equal(stock, 0);
});
```

**The test claims “everywhere,” but only checks the north warehouse.** Another
warehouse could still have notebooks.

### With it

```ts
it("should confirm the north warehouse has no notebooks", async () => {
  const stock = await northWarehouse.getStock("notebook");

  assert.equal(stock, 0);
});
```

### Why it matters

The claim matches the evidence actually checked. Test broader conclusions in the
module that receives the broader evidence.

## Give each case a reason to exist

**Add a case when it protects a different behavior—not just another example of
the same behavior.**

### Without it

For free shipping starting at 5000 cents:

```ts
it("should charge shipping for a 1000-cent cart", ...);
it("should charge shipping for a 2000-cent cart", ...);
it("should charge shipping for a 3000-cent cart", ...);
```

All three cover ordinary purchases below the threshold. None checks where the
rule changes.

### With it

```ts
it("should charge shipping for a 4999-cent cart", ...);
it("should waive shipping for a 5000-cent cart", ...);
```

### Why it matters

These cases protect both sides of the boundary. An incorrect `>` instead of
`>=` would fail the second test.

Additional examples earn their place by covering another rule, meaningful
variation or actual regression—not merely reaching a case count.

Repeated samples can also serve statistical or AI accuracy evaluation when that
purpose is explicit.
