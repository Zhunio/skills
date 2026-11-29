# Implementation examples

These generic examples illustrate design decisions, not mandatory syntax or
complete runnable programs.

## Visual grouping

Blank lines express purpose boundaries, not decoration or a minimum line count.
Keep related statements together; separate setup, guards, operations and outcomes
when the purpose changes, rather than separating every statement.
Use brace-wrapped, multiline `if` guards so the condition and its consequence
remain easy to scan. A formatter can normalize syntax; choosing these semantic
groups is the author's responsibility.

### Without it

```ts
const path = realpathSync(file);
if (extname(path) !== ".pdf") {
  throw new Error("Expected a PDF");
}
const pdfBytes = readFileSync(path);
return openDocument(pdfBytes);
```

### With it

```ts
const path = realpathSync(file);

if (extname(path) !== ".pdf") {
  throw new Error("Expected a PDF");
}

const pdfBytes = readFileSync(path);
return openDocument(pdfBytes);
```

The blank lines distinguish resolving the source, guarding its format and
opening its bytes. Reading and opening stay together because they share a purpose.

## Encapsulation

**Keep state private. Expose operations that control how it changes.**

### Without it

```ts
const counter = { value: 0 };

counter.value += 1;
counter.value = -100; // Any caller can bypass the intended behavior.
```

Every caller is responsible for changing the value correctly.

### With it

The counter allows reading and incrementing, but not arbitrary assignment.

**Class — each instance owns its state:**

```ts
class Counter {
  #value = 0;

  increment() { this.#value += 1; }
  getValue() { return this.#value; }
}
```

**Closure — each call creates private state:**

```ts
function createCounter() {
  let value = 0;

  return {
    increment() { value += 1; },
    getValue() { return value; },
  };
}
```

**Module — importers share private state:**

```ts
// counter.ts
let value = 0;

export function increment() { value += 1; }
export function getValue() { return value; }
```

### Why it matters

Callers request an action. **The owner of the state controls the change.** The
rule is enforced in one place instead of being remembered by every caller.

## High cohesion, low coupling

**Keep related behavior together. Let other code use it through a small interface.**

### Without it

Checkout handles both ordering and email details:

```ts
const order = await orders.create(cart);

const html = buildReceiptHtml(order);
const connection = await connectToEmailServer();
await sendEmail(connection, html);
```

Changing email delivery requires changing checkout.

### With it

Checkout requests the business action:

```ts
const order = await orders.create(cart);
await receipts.send(order);
```

Receipt formatting and delivery stay together:

```ts
// receipts.ts
export async function send(order: Order) {
  const html = buildReceiptHtml(order);
  await email.send(order.customerEmail, html);
}
```

### Why it matters

- **High cohesion:** receipt formatting and delivery live together.
- **Low coupling:** checkout knows how to request a receipt, not how email works.

Email delivery can change without changing the checkout workflow.

## Domain modeling and naming

**Represent business concepts explicitly, then use their names consistently in code.**

### Variables and properties

**Without it:**

```ts
interface Pdf {
  pages: readonly PdfPage[];
  content: Uint8Array;
}

interface PdfRendered {
  pages: readonly PdfPageRendered[];
  content: Uint8Array;
}
```

What does `content` contain—PDF bytes or image bytes? Which kind of pages does
`pages` contain?

**With it:**

```ts
interface Pdf {
  pdfPages: readonly PdfPage[];
  pdfBytes: Uint8Array;
}

interface PdfRendered {
  pdfPagesRendered: readonly PdfPageRendered[];
}

interface PdfPageRendered {
  pngBytes: Uint8Array;
}
```

The rendered page owns its image bytes. The same vocabulary carries through
local variables:

```ts
const pdfBytes = readFileSync(pdfPath);
const pdf = Pdf.open(pdfPath);
const pdfRendered = pdf.render();
const pdfPagesRendered = pdfRendered.pdfPagesRendered;
```

These snippets illustrate naming, not a requirement to expose private bytes or
read a file twice. `Pdf.open` belongs to a class implementation, omitted here.

**Types distinguish concepts; names carry those distinctions through the code.**
Name values by the domain concept and representation they contain. Apply that
vocabulary consistently to properties, parameters and local variables—not merely
`data`, `content` or `bytes`.

**Review check:** do names distinguish the actual representations, such as PDF
bytes, PNG bytes and extracted text?

### Functions

**Without it:**

```ts
function handle(car: Car) {
  car.location = "garage";
}
```

**With it:**

```ts
function parkCar(car: Car) {
  car.location = "garage";
}
```

Name the action the function performs. `handle` is vague; `parkCar` explains its
purpose.

### Classes

**Without it:**

```ts
class Manager {
  park(car: Car) { /* ... */ }
  retrieve(ticket: Ticket) { /* ... */ }
}
```

**With it:**

```ts
class ParkingGarage {
  park(car: Car) { /* ... */ }
  retrieve(ticket: Ticket) { /* ... */ }
}
```

Name the responsibility the class represents. `Manager` could manage anything;
`ParkingGarage` explains what its operations belong to.

### Why it matters

Readers can recognize the business concepts and actions without translating
generic or misleading names.

Names must match the model: a car is not a parking ticket, and a parking request
is not a completed parking operation.

## Abstraction

**Expose what an operation does. Hide how it does it.**

### Without it

```ts
const content = JSON.stringify(settings);
await writeFile("settings.json", content, "utf8");
```

The caller handles the format, path and encoding.

### Function

```ts
async function saveSettings(settings: Settings) {
  const content = JSON.stringify(settings);
  await writeFile("settings.json", content, "utf8");
}
```

The caller uses:

```ts
await saveSettings(settings);
```

### Class

```ts
class SettingsStore {
  async save(settings: Settings) {
    const content = JSON.stringify(settings);
    await writeFile("settings.json", content, "utf8");
  }
}
```

The caller uses:

```ts
await settingsStore.save(settings);
```

### Why it matters

Both let the caller express **“save these settings”** without handling storage
mechanics.

Use a function for a standalone operation. A class becomes useful when related
operations share configuration or state—not merely to wrap the function.

## Separation of concerns

**Keep business decisions separate from storage mechanics.**

### Without it

```ts
async function saveOrder(order: Order) {
  const shippingCents = order.subtotalCents >= 5000 ? 0 : 500;

  await database.insert("orders", { ...order, shippingCents });
}
```

Saving the order also decides its shipping price.

### With it

```ts
const shippingCents = calculateShipping(order.subtotalCents);
await saveOrder({ ...order, shippingCents });
```

Each function has one responsibility:

```ts
function calculateShipping(subtotalCents: number) {
  return subtotalCents >= 5000 ? 0 : 500;
}

async function saveOrder(order: OrderWithShipping) {
  await database.insert("orders", order);
}
```

### Why it matters

Shipping policy can change without changing storage code. Storage can change
without changing shipping policy.

## Emergent design

**Start with concrete behavior. Introduce structure when a real responsibility
becomes clear.**

### Start simple

```ts
const subtotalCents = quantity * unitPriceCents;
await orders.create({ subtotalCents });
```

One calculation does not need a pricing framework.

### As requirements grow

Checkout now calculates discounts and shipping:

```ts
const subtotalCents = quantity * unitPriceCents;
const discountCents = calculateDiscount(subtotalCents);
const shippingCents = calculateShipping(subtotalCents);
const totalCents = subtotalCents - discountCents + shippingCents;

await orders.create({ totalCents });
```

Pricing has become a distinct responsibility.

### Extract that responsibility

```ts
const price = pricing.calculate(quantity, unitPriceCents);
await orders.create(price);
```

The calculations move together into `pricing.calculate`.

### Why it matters

**The abstraction follows an actual need.** Start with understandable code, then
extract a meaningful responsibility—not a framework for requirements that may
never arrive.

## Dependency injection

**Give code the collaborators it needs instead of making it create them.**

### Without it

```ts
class Checkout {
  private payments = new StripePayments();

  async pay(order: Order) {
    await this.payments.charge(order.totalCents);
  }
}
```

Checkout chooses the payment provider.

### With it

```ts
interface Payments {
  charge(amountCents: number): Promise<void>;
}

class Checkout {
  constructor(private payments: Payments) {}

  async pay(order: Order) {
    await this.payments.charge(order.totalCents);
  }
}
```

Choose the provider during setup:

```ts
const checkout = new Checkout(new StripePayments());
```

### Why it matters

Checkout handles payment workflow without choosing the provider. Setup can
supply another implementation without changing checkout.

## SOLID

**Five principles for keeping responsibilities and dependencies manageable.**
Several overlap with the principles above.

### S — Single responsibility

Keep things that change for different reasons separate.

**Without it:**

```ts
class Order {
  calculateTotal() {}
  saveToDatabase() {}
  sendReceipt() {}
}
```

**With it:**

```ts
pricing.calculateTotal(order);
orders.save(order);
receipts.send(order);
```

### O — Open for extension, closed for modification

Support real variations without repeatedly changing the consumer.

**Without it:**

```ts
if (format === "pdf") { /* build PDF */ }
else if (format === "csv") { /* build CSV */ }
```

**With it:**

```ts
await exporter.export(report);
```

Each exporter owns its format. The reporting workflow stays unchanged.

### L — Substitutable implementations

Every implementation must honor the behavior its contract promises.

**Without it:**

```ts
class Penguin extends Bird {
  fly() { throw new Error("Cannot fly"); }
}
```

Code expecting a flying bird fails when given a penguin.

**With it:** require a flying capability only where flight is needed. A penguin
should not promise `fly()`.

### I — Small, focused interfaces

Consumers should depend only on capabilities they need.

**Without it:**

```ts
interface OrderService {
  find(id: string): Promise<Order>;
  save(order: Order): Promise<void>;
  refund(order: Order): Promise<void>;
}
```

**With it, for a screen that only reads orders:**

```ts
interface OrderReader {
  find(id: string): Promise<Order>;
}
```

### D — Depend on contracts

Business code should depend on a capability, not a particular provider.

**Without it:**

```ts
constructor(private payments: StripePayments) {}
```

**With it:**

```ts
constructor(private payments: Payments) {}
```

### Why it matters

These principles help isolate changes. **Use them to solve concrete design
problems—not to justify extra interfaces, classes or layers automatically.**

## DRY

**Keep each business rule in one place. Repeated lines alone do not require an
abstraction.**

### Without it

The free-shipping threshold is defined independently:

```ts
// checkout.ts
const freeShipping = subtotalCents >= 5000;
```

```ts
// deliveryEstimate.ts
const freeShipping = subtotalCents >= 5000;
```

Changing the threshold requires finding and updating both.

### With it

```ts
function qualifiesForFreeShipping(subtotalCents: number) {
  return subtotalCents >= 5000;
}
```

Both callers use the same rule:

```ts
const freeShipping = qualifiesForFreeShipping(subtotalCents);
```

### Why it matters

**One business rule has one owner.** Changing it updates every consumer
consistently.

Repeating simple setup in separate tests can still improve readability. Share
knowledge—not merely matching syntax.

## KISS and YAGNI

**Use the simplest design that meets the current need. Add flexibility when a
real requirement needs it.**

### Without it

An operation needs only an order ID, but accepts unnecessary options:

```ts
await orders.find({
  id: orderId,
  strategy: "default",
  cache: false,
  retries: 0,
});
```

### With it

```ts
await orders.find(orderId);
```

### Why it matters

The caller supplies only what the operation needs.

- **KISS:** keep the current solution easy to understand.
- **YAGNI:** avoid building flexibility for hypothetical requirements.

Add options when they serve actual needs—not simply because they might someday
be useful.
