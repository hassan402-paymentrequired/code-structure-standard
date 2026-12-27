---
name: team-standards
description: Our team's coding standards for every project. Use when writing, refactoring or placing frontend code (pages, components, hooks, services, data fetching, forms, types, error handling, payments and transfers), when writing comments, docs or tests in any stack, and when reviewing a PR, diff, file or codebase against our guidelines, even if standards are not mentioned.
---

# Team standards

One structure that everyone follows, so that any developer can open any project and know where things go.

## Read the part you need

| Task | Read |
|---|---|
| Building or changing React code | `references/frontend.md` |
| Writing comments, docs or tests, in any stack | `references/docs-and-tests.md` |
| Reviewing code | `references/review.md`, plus the files above that match the code |

Read more than one when the task covers more than one. A new page with tests needs the first two.

## Rules for every task

1. **The project's docs win.** Read its `docs/` folder and CLAUDE.md first, if present. If they differ from this skill, follow the project and mention the difference.
2. **Look before creating.** Search for an existing component, helper or pattern first, because duplicates are the main problem these standards prevent.
3. **Pending is not approved.** Do not roll out anything marked as pending. It needs a trial on one feature, a review, and documentation first.
4. **Stay in scope.** Suggest wider clean-ups instead of mixing them into unrelated work.
5. **Say when there is no rule.** Do not invent a standard. Follow the surrounding code and point out the gap.
