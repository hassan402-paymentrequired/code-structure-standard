# Code docs and tests

The test for every comment: can someone who did not write the code read it once and understand it? If they have to ask the author, rewrite it.

## Comments

Write simple, short, unambiguous sentences. Explain the purpose and anything surprising. Do not restate the code line by line, and do not comment code that is already obvious.

For anything with real behaviour (a job, service, hook or complex function), use the parts below that apply:

- **Goal:** what it achieves, in one sentence
- **Responsibility:** what it owns, and what it leaves to other code
- **Flow:** the steps in order
- **Edge cases:** what happens when data is empty, late, duplicated or fails
- **Needs fix / planned improvement:** known problems or upcoming changes

**Unclear:**

```ts
// The wallet and the business wallet from this endpoint kept in the wallet
// slice and the slice list and only fetches when the slice is empty.
```

**Clear:**

```ts
/**
 * Goal: Load the business's wallets for the wallet page.
 *
 * Flow:
 * 1. If the wallets are already in the store, return them.
 * 2. Otherwise, fetch them from the wallet endpoint and save them in the store.
 *
 * Edge case: Stored wallets are not refetched automatically. Call refresh()
 * after a change to get the latest balances.
 */
```

Read the code before describing it. If the behaviour or reason is unclear, ask or say so; never guess in a comment. When you change code, update its comment in the same change, because a wrong comment is worse than none.

## Project docs folder

Each project keeps its standards in `docs/`, so that people and AI reviewers work from the same rules. Create only the files that apply:

| File | Covers |
|---|---|
| `architecture.md` | Structure and how the parts fit together |
| `coding-standards.md` | Naming, structure and rules with examples |
| `services.md` | Services and service providers |
| `shared-state.md` | What state is shared and who owns it |
| `communication.md` | How modules or services talk to each other |
| `domains.md` | Business domains; mostly for backends |
| `testing.md` | Testing approach |
| `problem-areas.md` | Known weak spots to be careful with |

If a project already has a docs structure, keep its names. Document what the code does and what the team has decided. Label proposals as pending, not as standards. When a trial is approved, document it on that feature first, then extend it to others.

## Tests

Outline the cases before writing test code, so that a person can read the list and match it to the tests:

```
Recurring billing job
- Bills every institution that is due today
- Skips an institution that was already billed today
- Edge: no institutions are due, so it finishes without error
- Edge: one billing fails, and the others still run
```

1. Read the code and its comment. The goal, flow and edge cases usually give the test cases.
2. Write the outline: normal cases, failures, then edge cases.
3. Write one test per line, with a test name that matches the line.
4. Follow the project's existing test framework and style.
5. Run the tests and report the real result.

If a test shows that the code disagrees with its comment, report it. Do not change the test just to make it pass.
