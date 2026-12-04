# Domain naming

Name values by the concept and representation they hold. Keep that meaning
through every variable, parameter and mapping.

## Values

### Without it

```ts
interface RenderedPage {
  content: Uint8Array;
}
```

Is `content` PDF bytes, PNG bytes or text?

### With it

```ts
interface RenderedPage {
  pngBytes: Uint8Array;
}

const pdfBytes = readFileSync(pdfPath);
```

The name says what the bytes are. The same vocabulary carries through local
variables.

## Names that survive leaving their object

### Without it

```ts
const { id, name } = order.customer;
await sendInvoice(id, name);
```

Inside `customer`, `id` was clear. Once destructured, `id` of what?

### With it

```ts
const { customerId, customerName } = order.customer;
await sendInvoice(customerId, customerName);
```

Name fields so they still make sense after destructuring, flattening or
passing as arguments.

## Names that need no mapping

### Without it

```ts
interface Shipment {
  id: string;
  to: string;
  items: Item[];
  when: Date;
}

await shipmentStore.save({
  shipmentId: shipment.id,
  destination: shipment.to,
  itemCount: shipment.items.length,
  shippedAt: shipment.when,
});
```

Every save translates vague names into what they mean. Each caller repeats the
translation, and one typo stores the wrong field.

### With it

```ts
interface Shipment {
  shipmentId: string;
  destination: string;
  items: Item[];
  shippedAt: Date;
}

await shipmentStore.save(shipment);
```

The interface already uses the names storage needs, so nothing is translated.
When saving adds information, spread and add only that:

```ts
await shipmentStore.save({ ...shipment, savedAt: new Date() });
```

Real format conversions, such as camelCase to snake_case columns, happen once
inside `shipmentStore`, not at every call.

## Functions and classes

```ts
function handle(car: Car)   →   function parkCar(car: Car)
class Manager               →   class ParkingGarage
```

Name the action a function performs and the responsibility a class represents.
