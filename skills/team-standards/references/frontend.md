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

### Example: a page that follows the standard

This is the target for every page. It calls hooks, derives display data through utilities, and lays out components. Each component receives its own `loading` and `error`.

```tsx
import { useMemo } from "react";
import { CustomerGrowthChart, CustomerStats, CustomersTable, CustomerTierChart } from "@/components/customer";
import { Header, PeriodFilter, RecentWalletsList, Tabs } from "@/components/general";
import { useCustomers } from "@/hooks/useCustomers";
import { usePeriodFilter } from "@/hooks/usePeriodFilter";
import { useWalletList } from "@/hooks/useWalletList";
import { buildCustomerMetrics } from "@/utility/customerReports";
import { buildGrowthSeries } from "@/utility/monthlyGrowth";
import { ALL_TIME_PERIOD, PERIODS_WITH_ALL_TIME } from "@/utility/periodFilter";

const RECENT_WALLET_LIMIT = 10;

/*
|--------------------------------------------------------------
| Customers Page: layout and composition only.
| Stats → growth (70%) + tier/wallet donut (30%) →
| tabs: customers | recent wallets.
|--------------------------------------------------------------
*/
export default function CustomersPage() {
    const period = usePeriodFilter(ALL_TIME_PERIOD);
    const { customers, pagination, loading, error, refetch } = useCustomers(period.range);
    const wallets = useWalletList();
    const metrics = useMemo(() => buildCustomerMetrics(customers), [customers]);
    const growth = useMemo(() => buildGrowthSeries(customers, wallets.wallets), [customers, wallets.wallets]);

    return (
        <div className="min-h-screen bg-[#F7F9FB]">
            <Header />
            <main className="mx-auto w-full max-w-7xl px-4 py-6 lg:px-8">
                <div className="mb-6 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
                    <div>
                        <h1 className="text-xl font-semibold text-gray-900">Customers</h1>
                        <p className="mt-1 text-sm text-gray-500">Customer profiles associated with your business.</p>
                    </div>
                    <PeriodFilter filter={period} periods={PERIODS_WITH_ALL_TIME} />
                </div>

                <CustomerStats metrics={metrics} loading={loading} error={error} />

                <div className="grid grid-cols-1 items-stretch gap-6 lg:grid-cols-10">
                    <div className="lg:col-span-7">
                        <CustomerGrowthChart
                            data={growth}
                            loading={loading || wallets.loading}
                            error={error ?? wallets.error}
                        />
                    </div>
                    <div className="lg:col-span-3">
                        <CustomerTierChart
                            customers={customers}
                            loading={loading}
                            error={error}
                            wallets={{
                                distribution: wallets.typeDistribution,
                                total: wallets.wallets.length,
                                loading: wallets.loading,
                                error: wallets.error,
                            }}
                        />
                    </div>
                </div>

                <div className="mt-6">
                    <Tabs
                        label="Customer tables"
                        tabs={[
                            {
                                id: "customers",
                                label: "Customers",
                                content: (
                                    <CustomersTable
                                        customers={customers}
                                        pagination={pagination}
                                        loading={loading}
                                        error={error}
                                        onRetry={() => void refetch()}
                                    />
                                ),
                            },
                            {
                                id: "recent-wallets",
                                label: "Recent Wallets",
                                content: (
                                    <RecentWalletsList
                                        wallets={wallets.wallets.slice(0, RECENT_WALLET_LIMIT)}
                                        loading={wallets.loading}
                                        error={wallets.error}
                                        onRetry={() => void wallets.refetch()}
                                    />
                                ),
                            },
                        ]}
                    />
                </div>
            </main>
        </div>
    );
}
```

What to copy from it:

- Components used only by customers come from the customer folder. `Header`, `PeriodFilter`, `Tabs` and `RecentWalletsList` are used by other pages too, so they come from `general`.
- Passing `() => void refetch()` as `onRetry` is fine. A handler with its own logic belongs in the hook.
- Fixed values such as `RECENT_WALLET_LIMIT` are named constants.
- The comment at the top says what the page shows and in what order.

If a hook grows large, split it into smaller hooks by responsibility. Moving a mess from the page into one file does not fix it.

## Services

Keep the `services` layer. API calls go in services, hooks call services, and pages call hooks. Do not replace services with a `features` structure.

## Pending decisions: do not roll out yet

These were proposed but not approved. Each needs a trial implementation on one feature, then review, then documentation, before use elsewhere.

- **TanStack Query** for fetching, caching and invalidation, replacing hand-written caching. The trial is the transactions page.
- **Replacing Redux Toolkit slices** with a lighter state library.

Until they are approved, follow the project's existing data and state approach. Use the new libraries only in a project that already uses them, or when the user says the work is the trial. Do not migrate existing code on your own initiative.

## Comments

For comments, documentation or tests, also read `docs-and-tests.md` in this folder.

## Before finishing

- Page is at most 150 lines and holds no state, effects, API calls or handlers with logic
- Hook returns loading and error, and the page shows both
- Each component is in the right feature folder or in `general`
- No duplicate of an existing component
- No unapproved library was added
