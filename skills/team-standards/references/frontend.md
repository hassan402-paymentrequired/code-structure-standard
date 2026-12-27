# Frontend standards

The goal is one structure that everyone follows. Without it, each developer uses what they are familiar with, and the project ends up with duplicates such as a `ui` folder and a `common` folder doing the same job.

## Before writing code

1. Read the project's `docs/` folder if it has one. Where a project documents a different rule, the project's rule wins; mention the difference.
2. Look at how a similar page or component is already built.
3. Search the existing components before creating one, starting with `components/general`.

## Components

Components live in a standalone `components/` folder. Do not create a `features/` folder that holds components.

```
components/
  general/      shared: table, card, button, providers, side profile
  customer/     used only by the customer feature
  wallet/       used only by the wallet feature
```

- **Used by one feature:** put it in that feature's folder. Example: customer table columns, or a chart tooltip that only makes sense for customers.
- **Used by more than one feature:** put it in `general`.
- **A second feature now needs a feature component:** move it to `general`, remove feature-specific naming and assumptions, and update the imports. Do not import across feature folders and do not copy it.
- **Naming the shared folder:** use `general`, not `ui`, `common` or `shared`. If a project still has those, put new shared components in `general` and suggest the move. Do not do a mass move inside unrelated work.

Shared components stay generic. The general table renders whatever columns it receives; the customer feature owns the customer columns.

## Pages

A page lays out components and passes them what they need. It does no work itself, so anyone can open it and see what is on the screen.

- Maximum 150 lines. This is a ceiling, not a target; most pages should be far shorter.
- No `useState`, `useEffect`, API calls or submit handlers in the page.
- The page may call hooks and pass their results to components. It may also derive display data with a named utility inside `useMemo`, such as `buildCustomerMetrics(customers)`. The calculation itself lives in the utility, not in the page.
- The page may use the router, because navigation belongs to the page.
- If a page is too long, move logic to its hook and sections to components. Do not compress the formatting to fit.

## Page hooks

State, effects and handlers go in hooks, such as `useLogin` or `useCustomers`. A page can use more than one: a hook for its data, and shared hooks such as `usePeriodFilter`. Place them where the project already keeps hooks.

The hook exposes only what the page needs:

| Kind | Return |
|---|---|
| Reading data | the data under a clear name (`customers`), `loading`, `error`, `refetch` |
| Submitting | `submit`, the returned data, `loading`, `error` |

Always return the error, and always show it on the page. Never swallow it.

### What a page looks like

From top to bottom, a page:

1. Has a short comment saying what it shows and in what order
2. Calls its hooks
3. Derives display data with named utilities, if it needs any
4. Returns the layout, made of components

```tsx
/* Orders page: layout only. Stats, then the orders table. */
export default function OrdersPage() {
  const { orders, loading, error, refetch } = useOrders();
  const metrics = useMemo(() => buildOrderMetrics(orders), [orders]);

  return (
    <PageLayout title="Orders">
      <OrderStats metrics={metrics} loading={loading} error={error} />
      <OrdersTable orders={orders} loading={loading} error={error} onRetry={() => void refetch()} />
    </PageLayout>
  );
}
```

- Give each component its own `loading` and `error`, so one failed request does not blank the whole page.
- Passing `() => void refetch()` as `onRetry` is fine. A handler with its own logic belongs in the hook.
- Name fixed values as constants, such as `RECENT_ORDER_LIMIT`.

If a hook grows large, split it into smaller hooks by responsibility. Moving a mess from the page into one file does not fix it.

## Services

Keep the `services` layer. A service function makes one API call and returns the data. It knows nothing about React or caching. Do not replace services with a `features` structure.

## Data fetching: TanStack Query

Use TanStack Query for all server data. Do not hand-write caching with local storage or Redux, and do not copy query results into Redux.

```
services/     the API calls
queries/      GET requests: one hook per request, calls a service
mutations/    create, update, delete: one hook per action, calls a service
```

The order is always: page → hook → query or mutation → service. If a page needs only the query and nothing else, it can call the query hook directly; do not add a wrapper that does nothing.

### Queries

```ts
// queries/useCustomersQuery.ts
export function useCustomersQuery(range: DateRange) {
  return useQuery({
    queryKey: customerKeys.list(range),
    queryFn: () => customerService.getCustomers(range),
    staleTime: STALE_TIME.normal,
  });
}
```

- Keep each feature's query keys in one place, such as `customerKeys`, so queries and mutations use the same keys.
- Put everything that changes the result in the key: filters, page number, date range.

### Cache time

Set `staleTime` on every GET request, based on how urgent it is for the user to see fresh data. Ask: what goes wrong if this is a few minutes old?

| Level | `staleTime` | Use for |
|---|---|---|
| `urgent` | 0 | Wallet balance, transaction status |
| `normal` | 1 minute | Lists and dashboards: customers, transactions |
| `slow` | 10 minutes | User profile, business settings |
| `fixed` | 1 hour | Data that rarely changes: banks, countries |

Define these once as `STALE_TIME` constants instead of writing numbers in each query. If you are unsure of the level, choose the fresher one.

`staleTime: 0` refetches when the component mounts or the window regains focus. It does not poll. If the screen must update while the user watches, add `refetchInterval`.

Unused data is removed from the cache after 5 minutes by default. For `slow` and `fixed` data, set `gcTime` to at least the `staleTime`, or it is fetched again too early.

### Mutations

```ts
// mutations/useInviteCustomer.ts
export function useInviteCustomer() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: customerService.inviteCustomer,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: customerKeys.all }),
  });
}
```

After a successful change, invalidate every query that the change affects, including other features. A transfer changes both the transactions and the wallet balance. Invalidation refreshes the data whatever its cache time.

### Existing code

New code follows this rule. Move old hand-written fetching over when you are already changing that code or when asked, one feature at a time.

## Error handling

Every failure must reach the user as a clear message with a next step. Never leave an empty `catch`, and never only `console.log` an error.

### One error shape

Convert every failure to one shape in the API client, so hooks and components never deal with raw responses:

```ts
type AppError = {
  message: string;                       // safe to show to the user
  status?: number;                       // missing when there was no response
  fieldErrors?: Record<string, string>;  // form field name -> message
};
```

Map the project's real API error format to this in one function. Check an actual error response first; do not guess the format.

### Where to show it

| What failed | Show |
|---|---|
| Loading one section | A message with a retry button in that section; the rest of the page keeps working |
| Refreshing data already on screen | Keep the old data and say it could not be updated |
| Loading what the whole page depends on | Full error state with retry |
| A form field | Under that field |
| A form submission | At the top of the form; keep what the user typed |
| An action outside a form, such as a delete button | Toast |
| A crash while rendering | Error boundary around the page |

Show each error once, not as both a toast and an inline message. An empty list is not an error; give it its own empty state.

### By status

- **401:** handle once in the API client: clear the session and send the user to login. A 401 from the login request itself means wrong details, so show that on the form.
- **403:** say they do not have access. Do not log them out.
- **422 or 400 with field errors:** show them on the fields.
- **5xx or no response:** say something went wrong or the connection failed, and offer a retry. Never show raw server messages or stack traces.

TanStack Query retries failed queries 3 times by default. Turn that off for 4xx errors, because repeating the same request will not fix them.

## Money

These rules apply to transfers, payments, withdrawals and anything else that moves money. A mistake here costs a user real money, so follow them even in quick work.

### Sending

- Show a confirm step with the amount, fee and recipient before sending.
- Disable the button while the request is sending.
- Never retry automatically. Leave `retry` off on the mutation, and exclude these requests from any retry in the API client.
- Set `networkMode: "always"` on the mutation. By default, TanStack Query pauses a mutation while offline and sends it when the connection returns, which could send money after the user has given up.
- If the backend supports idempotency keys, create one when the user confirms and reuse it for every attempt at that same transfer. Use a new key only for a new transfer. If the backend does not support them, tell the user, because the frontend alone cannot fully prevent duplicates.

### After sending

- **A timeout or lost connection is not a failure.** The money may have moved. Say the transfer is being confirmed, then check its status. Do not say it failed or invite the user to send again.
- Do not change the balance on screen before the server confirms it.
- Invalidate the balance and transactions in `onSettled`, not only `onSuccess`, because the result can be unknown.

### Amounts

- Know whether the API uses naira or kobo, and convert in one place only. Put the unit in the name, such as `amountInKobo`.
- Calculate in whole kobo, not decimals, because `0.1 + 0.2` is not exactly `0.3` in JavaScript.
- Fees, totals and limits come from the backend. The frontend may show an estimate, but the backend decides.
- Format every amount with one shared function, such as `formatNaira`. Do not write `₦` or `toFixed` in components.
- Never log PINs, card details or full account numbers.

## Types

- Do not use `any`. If the type is truly unknown, use `unknown` and check it before use.
- Keep API request and response types in one place, where the project already keeps types. Services use them, and everything else gets its types from there. Do not redefine the same type in a component.
- Match types to the real API response, including fields that can be `null`.
- Do not use `as` or `!` to silence an error. Fix the type or handle the missing case.
- Use a union for fixed values: `"pending" | "successful" | "failed"`, not `string`.

## Forms

Build every form the same way, with the form and validation libraries the project already uses. Do not add a second one. If the project has none, ask before choosing.

- Write the validation rules once, in a schema, and get the form's type from the schema.
- Form state lives in the form component or its hook. The page only renders the form.
- Validate on submit first, then update a field's error as the user corrects it.
- Every input has a label, and its error appears under it in plain words: "Enter a 10-digit account number", not "Invalid input".
- Disable the submit button while sending, and show that it is working.
- Show backend field errors on the matching fields. Frontend validation helps the user; it does not replace backend validation.

## Pending decision: do not roll out yet

**Replacing Redux Toolkit** with a lighter state library was proposed but not approved. It needs a trial on one feature, then review, then documentation. Until then, keep Redux for shared client state, such as UI state. Server data belongs in TanStack Query.

## Comments

For comments, documentation or tests, also read `docs-and-tests.md` in this folder.

## Before finishing

- Page is at most 150 lines and holds no state, effects, API calls or handlers with logic
- Hook returns loading and error, and the page shows both
- Each component is in the right feature folder or in `general`
- No duplicate of an existing component
- Server data uses a query or mutation hook, and every query sets its `staleTime`
- Each mutation invalidates the queries it affects
- Every failure shows a clear message in the right place, once
- Anything that moves money follows every rule in the Money section
- No `any`, and no repeated API types
- Forms use the project's one form setup, with errors under the fields
- No unapproved library was added
