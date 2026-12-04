# Visual grouping

Blank lines mark changes in purpose. Use braced, multiline `if` guards.

## Without it

```ts
async function importInvoices(path: string) {
  const csv = await readFile(path, "utf8");
  const rows = parseCsv(csv);
  if (!rows.length) throw new Error("No invoices in file");
  const invoices = rows.map(toInvoice);
  const existing = await invoiceStore.findNumbers(invoices);
  const newInvoices = invoices.filter((invoice) => !existing.has(invoice.invoiceNumber));
  await invoiceStore.insert(newInvoices);
  return newInvoices.length;
}
```

## With it

```ts
async function importInvoices(path: string) {
  const csv = await readFile(path, "utf8");
  const rows = parseCsv(csv);

  if (!rows.length) {
    throw new Error("No invoices in file");
  }

  const invoices = rows.map(toInvoice);
  const existing = await invoiceStore.findNumbers(invoices);
  const newInvoices = invoices.filter((invoice) => !existing.has(invoice.invoiceNumber));

  await invoiceStore.insert(newInvoices);
  return newInvoices.length;
}
```

Four groups, one per purpose: read, guard, skip existing, save. The braced
guard makes the stop condition easy to find. Group tests the same way: setup,
workflow, expectations, cleanup.
