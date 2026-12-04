---
name: software-engineering
description: 'Use when designing, implementing, refactoring or reviewing code, or writing and updating tests. Write workflow-first domain code in cohesive feature folders, make focused changes, and verify through public behavior with explicit expectations.'
---

# Software engineering

Make code explain its purpose and workflow from top to bottom. Use domain
names, keep related details together, and hide plumbing without hiding intent.
Judge abstractions by how much easier they make the code to understand—not by
how many lines they remove.

## Why

- Passing tests do not prove understandable design.
- More classes and files do not guarantee better structure.
- Useful abstractions emerge during implementation.

## Example

**User request:**

> Read a PDF and render its pages for AI review, use the findings to annotate
> the PDF, save the annotated copy and return the findings.

**Expected code:**

```javascript
async reviewPdf(source, destination) {
  const pdf = await this.pdfs.read(source);
  const pages = await this.pdfs.render(pdf);
  const findings = await this.ai.review(pages);
  const annotated = await this.pdfs.annotate(pdf, findings);
  await this.pdfs.write(annotated, destination);
  return findings;
}
```

The method reads like the request. Each line names a domain action; rendering,
AI sessions and file formats live behind `pdfs` and `ai`.

## Working method

### 1. Understand

Before editing, read the project guidance (AGENTS.md, README), the module that
owns the behavior, its callers and its tests.

Done when you can state:
- what must change and what must stay the same
- which module owns the behavior
- which observable result will prove it works

### 2. Decide

Make routine choices yourself: names, file placement, extracting helpers, test
structure, and following existing patterns.

Stop and ask only when:
- the request has several reasonable readings that lead to different results
- the change would alter a public interface, data format or stored records
- the action is destructive, external or outside the requested scope

When you ask, give your recommendation and the reason for it.

### 3. Build

Write the concrete workflow first, as in the Example. Change only what the task
needs; keep working interfaces and unrelated code unchanged.

Before each of these actions, read its reference:

| When you are about to… | Read |
|---|---|
| create a file or folder | `references/code/feature-folders.md` |
| name a variable, field or type, or map data between shapes | `references/code/naming.md` |
| create a type whose values must follow a rule, or let a caller change another module's state | `references/code/encapsulation.md` |
| decide which module new logic belongs in | `references/code/separation.md` |
| add a constructor parameter or option | `references/code/dependencies.md` |
| extract a function, class or module | `references/code/simple-design.md` |
| reuse logic or values that appear twice | `references/code/dry.md` |
| group statements or write an `if` guard | `references/code/visual-grouping.md` |
| write or change a test | `references/testing.md` |

Read each reference once per task, then apply it. Examples show decisions, not
mandatory syntax; follow the surrounding code's language and conventions.

### 4. Verify

Run the project's tests and typecheck; find the commands in package.json or the
README. For a bug fix, reproduce the failure before fixing it.

A mock, a successful compile or a narrow test does not prove behavior it does
not exercise.

If a check fails, fix it and run it again. Stop only if the fix needs a decision
from step 2.

Then read your own diff. Check each change against the table in step 3, and
remove unrelated changes and structure the task did not need.

### 5. Report

Lead with the result, then state:
- what changed
- which checks ran and their outcome
- what remains unverified or blocked, and why

Never describe unverified behavior as verified.
