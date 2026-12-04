# Encapsulation

A module owns its rules, so callers cannot create or change it into an invalid
state.

## Without it

```ts
const deliveryWindow = {
  start: new Date("2026-05-10"),
  end: new Date("2026-05-01"),
};
```

The window ends before it starts. Every function that receives a window must
check it again, and any one that forgets has a bug.

## With it

```ts
class DeliveryWindow {
  readonly start: Date;
  readonly end: Date;

  constructor(start: Date, end: Date) {
    if (end < start) {
      throw new Error("Delivery window ends before it starts");
    }

    this.start = start;
    this.end = end;
  }

  contains(date: Date) {
    return this.start <= date && date <= this.end;
  }
}
```

The rule is checked once, when the window is created. Any `DeliveryWindow`
that exists is valid, so code receiving one needs no checks. Callers ask
`contains(date)` instead of repeating the comparison.
