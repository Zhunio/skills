# Feature-first organization

Put everything a feature needs in its folder.

## Without it

```text
src/
├── services/   orders.ts, receipts.ts
├── prompts/    receipt_prompt.md
└── tests/      orders.test.ts, receipts.test.ts
```

Changing receipts means editing three folders.

## With it

```text
src/
├── orders/     orders.ts, orders.test.ts
└── receipts/   receipts.ts, receipt_prompt.md, receipts.test.ts
```

A feature's code, tests, prompts and assets change together, so they live
together. Create `shared/` only when two features actually use the same code.
