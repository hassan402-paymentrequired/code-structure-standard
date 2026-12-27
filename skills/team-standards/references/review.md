# Standards review

Check code against the rules the team has written down, not personal taste. Every finding should point to a rule or to a real bug.

## 1. Load the rules

The project's `docs/` folder and CLAUDE.md come first. Then read `frontend.md` for React code and `docs-and-tests.md` for comments, docs and tests.

## 2. Set the scope

Review what the user named. If they named nothing, review the current diff. For a whole codebase, go one area at a time: components, pages, hooks, services, then comments and tests.

## 3. Check

Read the surrounding code before judging; a line can look wrong alone and be right in context.

- **Structure:** files are in the right place, with no duplicated component or helper
- **Pages:** at most 150 lines, layout only, logic in the hook
- **Hooks:** loading and error are returned and shown
- **Services:** API calls are not made directly in pages or components
- **Data fetching:** server data goes through `queries/` and `mutations/`, each query's `staleTime` fits how urgent the data is, and mutations invalidate what they change
- **Errors:** no swallowed errors, no raw server messages, and each failure is shown once in the right place
- **Money:** no double submit, automatic retry or early balance change; a timeout is treated as unknown, not failed
- **Types and forms:** no `any` or repeated API types; forms use one setup and show errors on the fields
- **Comments:** clear to someone who did not write the code, and still true
- **Tests:** cases are outlined, including edge cases
- **Pending decisions:** no unapproved library or pattern was rolled out
- **Bugs and performance:** only problems you can explain with a concrete case

Apply frontend checks only to frontend code.

## 4. Report

```
## Verdict
Approve / Approve with changes / Needs changes, with one sentence why

## Must fix
- path/file.tsx:42: what is wrong. Rule: which one. Fix: what to do.

## Should fix
- same format

## Questions
- anything the rules do not settle
```

Omit empty sections. Put bugs and broken rules under Must fix, with money problems first, and smaller improvements under Should fix. Group repeated problems into one finding with all the locations. If the code is clean, say so briefly instead of searching for something to report.

## 5. Fixing

Report first; change code only when the user asks. Then fix one finding at a time, keep behaviour the same, and run the project's tests.

If the team disagrees with a rule, suggest updating the documented standard so that the next review uses the new decision.
