---
name: software-engineering
description: 'Use when designing, implementing, refactoring or reviewing code, or writing and updating tests. Apply workflow-first code, focused module boundaries, and tests with visible inputs, public operations and explicit expectations.'
---

# Software engineering

Make code explain its purpose and workflow from top to bottom.

Keep the business example, public workflow and expected result visible together.
Hide plumbing without hiding intent. Judge abstractions by how much easier they
make the code to understand—not by how many lines they remove.

Use blank lines to group related statements and separate changes in purpose.
Use brace-wrapped, multiline `if` guards. See
[visual grouping](references/implementation.md#visual-grouping) for examples
that also apply to tests.

## Read the examples

- Before designing, implementing or refactoring production code, read
  [implementation examples](references/implementation.md).
- Before writing or refactoring tests, read
  [testing examples](references/testing.md).
- During review, read the references relevant to the changed code and apply
  the project's documented standards.

Examples demonstrate decisions, not mandatory syntax. Adapt them to the
language, domain and surrounding code.

## Principles

| Principle | Intention |
|---|---|
| Encapsulation | Let a module own its state and rules. |
| High cohesion, low coupling | Keep related behavior together behind a small interface. |
| Domain modeling and naming | Represent business concepts and name them consistently. |
| Abstraction | Hide mechanics while preserving intent. |
| Separation of concerns | Give different responsibilities clear owners. |
| Emergent design | Understand concrete behavior before generalizing it. |
| Dependency injection | Supply meaningful collaborators. |
| SOLID | Use focused responsibilities and substitutable contracts where useful. |
| DRY | Share business knowledge, not merely matching lines. |
| KISS and YAGNI | Solve the current need with the smallest adequate design. |

## Working method

1. Establish the required behavior and its responsible module.
2. Write the concrete workflow and explicit expectations.
3. Extract responsibilities when doing so improves understanding.
4. Verify the behavior and review the result.

For an unfamiliar test style, draft one representative test for approval before
expanding the suite. Reuse an approved pattern without repeatedly asking for
approval.

## Before completion

- Can a reader follow the business workflow?
- Do names and responsibilities match the actual behavior?
- Are test inputs and expected results visible?
- Does each additional case provide distinct protection?
