# Testing

Test what a caller sees: give a concrete input to the real public operation and
check an explicit expected result. A reader should see the example, the
workflow and what correct means without opening another file. Keep plumbing
out of the test and keep the behavior in it. Each test should protect something
the others don't.

## Test public behavior at its owner

Call the public operation callers use. A refactor that keeps the contract must
not break the test.

### Without it

```ts
it("should find an order written as 'SO 196318'", async () => {
  const database = { query: mock.fn(async () => [{ order_id: "SO196318" }]) };
  const orders = new Orders(database);

  const order = await orders.find("SO 196318");

  assert.deepEqual(database.query.mock.calls[0].arguments, [
    "SELECT * FROM orders WHERE order_id = ?",
    ["SO196318"],
  ]);
  assert.equal(order.orderId, "SO196318");
});
```

The test copies `find`'s implementation: the SQL, the column name and the
normalized parameter. Rewriting the query breaks it, and the mock returns the
order no matter what was asked.

### With it

```ts
it("should find an order written as 'SO 196318'", async () => {
  const orders = createOrders([{ orderId: "SO196318" }]);

  const order = await orders.find("SO 196318");

  assert.equal(order.orderId, "SO196318");
});
```

The test proves what callers rely on: the order is found however it is written.
How `find` queries and normalizes can change freely.

## Show the workflow, not the plumbing

Keep infrastructure out of the test so the workflow is easy to see. When a
module owns its setup, the test just creates it.

### Without it

```ts
it("should total two notebooks", async () => {
  const directory = await mkdtemp(join(tmpdir(), "shop-"));
  const database = new DatabaseSync(join(directory, "shop.sqlite3"));
  database.exec(readFileSync("schema.sql", "utf8"));
  const shop = new Shop({ database });

  const cartId = await shop.carts.create({
    items: [{ productId: "notebook", quantity: 2, unitPriceCents: 500 }],
  });
  const order = await shop.checkout.placeOrder(cartId);

  assert.equal(order.subtotalCents, 1000);

  database.close();
  await rm(directory, { recursive: true });
});
```

Half the test is setup and teardown that `Shop` should own. If the assertion
fails, cleanup never runs.

### With it

```ts
it("should total two notebooks", async (t) => {
  const shop = new Shop({ inMemory: true });
  t.after(() => shop.close());

  const cartId = await shop.carts.create({
    items: [{ productId: "notebook", quantity: 2, unitPriceCents: 500 }],
  });
  const order = await shop.checkout.placeOrder(cartId);

  assert.equal(order.subtotalCents, 1000);
});
```

`Shop` owns its database, so the test reads input → workflow → result.
`t.after` registers cleanup so it runs even when the test fails. Hard-to-set-up
tests usually mean the module asks callers for what it should own.

## Make expectations easy to read

Write the expected result so a reader sees the answer at a glance.

### Without it

```ts
for (const order of orders) {
  const flags = order.flags.split(";");

  if (order.subtotalCents >= 5000) {
    assert.ok(flags.includes("FREE_SHIPPING"));
  } else {
    assert.ok(!flags.includes("FREE_SHIPPING"));
  }

  assert.ok(flags.includes("PAID"));
}
```

To learn what each order should look like, the reader has to run the loop, the
split and the branch in their head.

### With it

```ts
assert.deepEqual(
  orders.map(({ orderId, flags }) => ({ orderId, flags })),
  [
    { orderId: "SO1", flags: "PAID" },
    { orderId: "SO2", flags: "PAID;FREE_SHIPPING" },
  ],
);
```

One row per order, with the answer written out.

## Check what happened, not that something was called

Assert on the result a caller would see, not on which functions ran.

### Without it

```ts
it("should send an email", async () => {
  mock.method(emailService.transporter, "sendMail", async () => ({}));
  mock.method(emailService, "appendEmailToSentFolder", async () => {});

  const sentMailInfo = await emailService.sendEmail({
    to: "john@live.com",
    subject: "Q1 tax report",
    html: "<p>Report attached</p>",
  });

  assert.deepEqual(sentMailInfo, {});
});
```

Both private steps are mocked, and the test checks that it got back the mock's
own `{}`. It passes no matter what the email says or where it goes.

### With it

```ts
it("should send an email", async () => {
  const emailService = new EmailService({ transport: { jsonTransport: true } });

  const sent = await emailService.sendEmail({
    to: "john@live.com",
    subject: "Q1 tax report",
    html: "<p>Report attached</p>",
  });

  const message = JSON.parse(sent.message);
  assert.equal(message.to[0].address, "john@live.com");
  assert.equal(message.subject, "Q1 tax report");
});
```

Nodemailer's JSON transport builds the real message without sending it, so the
test checks who it goes to and what it says.

## Name each behavior as its own test

Give each behavior its own test, named for what it proves.

### Without it

```ts
const cases = [
  { name: "case 1", quarter: 1, year: 1996, exists: false },
  { name: "case 2", quarter: 1, year: 1996, exists: true },
];

for (const { name, quarter, year, exists } of cases) {
  it(name, async () => {
    if (exists) {
      await taxReports.create({ quarter, year });
    }

    const result = await taxReports.create({ quarter, year });

    exists ? assert.equal(result.message, "Duplicate tax report") : assert.ok(result.id);
  });
}
```

"case 1" and "case 2" say nothing, and one body serves two behaviors through a
flag.

### With it

```ts
it("should create a tax report", async () => {
  const report = await taxReports.create({ quarter: 1, year: 1996 });

  assert.equal(report.fiscalYear, 1996);
});

it("should reject a duplicate tax report", async () => {
  await taxReports.create({ quarter: 2, year: 1996 });

  await assert.rejects(taxReports.create({ quarter: 2, year: 1996 }), {
    message: "Duplicate tax report",
  });
});
```

The names list the behaviors, and each body shows only its own workflow.

## Claim only what the test checks

Name the test for the evidence it actually checks.

### Without it

```ts
it("should confirm notebooks are sold out everywhere", async () => {
  const stock = await northWarehouse.getStock("notebook");

  assert.equal(stock, 0);
});
```

The name says "everywhere"; the test checks one warehouse.

### With it

```ts
it("should confirm the north warehouse has no notebooks", async () => {
  const stock = await northWarehouse.getStock("notebook");

  assert.equal(stock, 0);
});
```

Test a broader claim in the module that has the broader evidence.

## Give each case a reason to exist

Add a case only when it protects a behavior the others don't. Free shipping
starts at 5000 cents.

### Without it

```ts
it("should charge shipping for a 1000-cent cart", ...);
it("should charge shipping for a 2000-cent cart", ...);
it("should charge shipping for a 3000-cent cart", ...);
```

Three cases, one behavior. None checks where the rule changes.

### With it

```ts
it("should charge shipping for a 4999-cent cart", ...);
it("should waive shipping for a 5000-cent cart", ...);
```

Both sides of the boundary. Writing `>` instead of `>=` fails the second test.
Repeated samples are fine when the stated purpose is measuring AI accuracy.

## Write tests in passes

Write each test in full first. Extract a helper, or later a class, only after
the same setup repeats and extracting it makes the tests easier to read.

### Without it

```ts
class CheckoutScenario {
  #shop = new Shop({ inMemory: true });
  #items: Item[] = [];

  withNotebooks(quantity: number) {
    this.#items.push({ productId: "notebook", quantity, unitPriceCents: 500 });
    return this;
  }

  async expectSubtotal(cents: number) {
    const cartId = await this.#shop.carts.create({ items: this.#items });
    const order = await this.#shop.checkout.placeOrder(cartId);
    assert.equal(order.subtotalCents, cents);
    this.#shop.close();
  }
}

it("should total two notebooks", () =>
  new CheckoutScenario().withNotebooks(2).expectSubtotal(1000));
```

A test framework was built for one test. The workflow, the expectation and the
cleanup are hidden inside it.

### With it

```ts
it("should total two notebooks", async (t) => {
  const shop = new Shop({ inMemory: true });
  t.after(() => shop.close());

  const cartId = await shop.carts.create({
    items: [{ productId: "notebook", quantity: 2, unitPriceCents: 500 }],
  });
  const order = await shop.checkout.placeOrder(cartId);

  assert.equal(order.subtotalCents, 1000);
});
```

A plain test. When several tests repeat the same setup, extract that part, and
keep the workflow and expectation in each test.

## Bug fixes: reproduce, then fold in

Write a test that fails for the bug, then fix it. If a workflow test can cover
the case, move the protection there and delete the focused test.

### Without it

```ts
it("should price a cart with a coupon", ...);
it("regression #42: coupon applied twice", ...);
it("regression #57: coupon on empty cart", ...);
```

One test per past bug, most repeating the workflow test.

### With it

```ts
it("should price a cart with a coupon", ...);         // its input now exposes #42
it("should reject a coupon on an empty cart", ...);   // kept: no workflow test reaches it
```

Keep a separate regression test only when the workflow cannot reach the case.
