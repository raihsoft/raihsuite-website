# CODEX Handoff

## Current Task

- **Task:** Change the ILU order-status ticker on `codex/ilu-latest-orders-ribbon` to display the latest ten individual orders across clubs instead of cumulative totals or one order per club.
- **Goal / expected behavior:** Keep only orders whose status is exactly `APPROVED`, flatten each organization's nested `orders`, sort newest-first by `order_date` and numeric `order_number` suffix for same-day entries, and display up to ten records exactly once. Repeated clubs are expected when their approved orders are among the latest ten. A new approved order enters first and replaces the oldest beyond the ten-order window. Keep automatic horizontal scrolling, manual swipe, and existing refresh behavior without duplicate list entries.
- **Reason:** User clarified that if a club has multiple recent orders, all of them should appear in the latest-orders ticker.
- **Scope exclusions:** Do not alter aggregate totals/leaderboard calculations, API base URL, polling cadence, backend, or staging/main. No push or deployment was requested.
- **Authorization boundary:** User authorized the ticker implementation and clarified the latest-order semantics. User did not authorize pushing or deployment.

## Verified Current State

- **VERIFIED FROM REPOSITORY (2026-10-29):** Project root is `D:\work\raihsoft-web\raihsuite-website`. The ticker renders up to ten nested individual orders whose status is exactly `APPROVED`, sorted by `order_date` then numeric `order_number` suffix; repeated club names are allowed and each is rendered once. Only the first/latest order gets a small rose square marker, inter-order dot separators are removed, and the “Latest Orders” label is hidden on phone widths. The single list auto-scrolls horizontally, pauses while hovered/pressed, supports manual swipe, and cycles back to start without duplicate entries; reduced-motion preference disables auto-scroll.
- **VERIFIED FROM GIT (2026-10-29):** Branch `codex/ilu-latest-orders-ribbon`, HEAD `904f871cbf406ba8930b01c4c4ba614be9d64f44` (`test`), parent `ba215bfa18f8d318289e0b9c8dd612aec24e5b64`. `origin/staging` remains an ancestor via the staging merge. Latest-order data changes are in HEAD. At the latest snapshot, only `src/app/ilu/order-status/IluOrderStatusPageClient.tsx` is modified and `CODEX_HANDOFF.md` is untracked. No upstream is configured.
- **VERIFIED FROM TESTS (before ticker update, 2026-10-29):** `pnpm exec tsc --noEmit --incremental false` and `pnpm build` exited 0 after the staging merge; build skipped lint. `git diff --check HEAD^1 HEAD` reported a trailing blank line at EOF in `src/app/ilu/donate/page.tsx`. No checks have been run after the ticker update.
- **VERIFIED FROM RUNTIME (2026-10-29):** Local GET smoke checks returned HTTP 200 for `/ilu/order-status`, `/ilu/donate`, `/donate`, and `/donation`. This verifies route responses only; donation submission and payment were not exercised. `pnpm dev` was restarted after the production build.
- **UNVERIFIED:** Current remote feature branch parity and backend tenant isolation/authorization for the donation APIs.
- **DOCUMENTATION CLAIM:** No applicable repository/nested `AGENTS.md` was found in this project; the current user-provided AGENTS instructions govern.
- **VERIFIED FROM RUNTIME / API (2026-10-29):** Read-only GET to staging `order_by_organization` with tenant 73/fundraising ILU041 returned HTTP 200, `results[]` containing 7 organizations and 60 nested orders; the order rows expose `order_number`, `order_date`, `quantity`, and `status`.
- **UNVERIFIED:** Backend documentation guaranteeing monotonic numeric `order_number` suffixes for same-day ordering is absent; the observed staging payloads use descending numeric suffixes. The ticker relies on that behavior for same-day tie-breaking.
- **BUSINESS DECISION REQUIRED:** None for merging the requested staging snapshot. Donation endpoint semantics and allowed tenant fallback scope still require backend confirmation before treating the flow as production-safe.

## Branch / Worktree

- **Project/root:** `D:\work\raihsoft-web\raihsuite-website`
- **Branch:** `codex/ilu-latest-orders-ribbon`
- **HEAD:** `ba215bfa18f8d318289e0b9c8dd612aec24e5b64`
- **Merge parents:** feature `f85e51ef91069ef656bb03892d7d40c054699baf`; staging `911b8268407d39a4904b173123d859ba27289753`.
- **Worktree:** `D:/work/raihsoft-web/raihsuite-website` (the only worktree listed for this repository at inspection time)
- **Snapshot timing:** 2026-10-29 15:16 IST, after staging merge and checks, before refreshing this file.
- **Pre-implementation Git status:** application source clean; only `CODEX_HANDOFF.md` untracked. No merge conflicts; no upstream is configured for the current branch.
- **Post-write Git status:** `src/app/ilu/order-status/IluOrderStatusPageClient.tsx` modified; `CODEX_HANDOFF.md` remains untracked. No push or deployment performed.

## Existing Uncommitted Work

- `src/lib/iluService.ts` latest-order aggregation is present in HEAD `904f871`; the current uncommitted page change removes ticker duplication and auto-looping.
- `CODEX_HANDOFF.md` remains local-only untracked handoff work. It was not included in the merge commit; do not assume it exists on another checkout.

## Files Changed

- Staging merge commit `ba215bf` brings 15 paths: `.env.example`; donation route pages and `IluDonatePageClient.tsx`; two `.bak` files; `IluOrderPageClient.tsx`; `IluOrderStatusPageClient.tsx` and its route metadata; ILU landing page/header; payment details component; `iluService.ts`; and `tsconfig.tsbuildinfo`.
- `CODEX_HANDOFF.md` — updated after integration to reflect the verified merge and current risks; untracked and excluded from commit.
- `src/lib/iluService.ts` — committed in HEAD; exposes `latestClubOrders` separately from aggregate summaries, flattening nested organization orders with exact `APPROVED` status and sorting by order date/number.
- `src/app/ilu/order-status/IluOrderStatusPageClient.tsx` — uncommitted ticker presentation change displays the first ten latest individual order rows once with single-list auto-scroll; repeated clubs are allowed. Existing totals and refresh triggers remain unchanged.

## Completed Work

- Added a ticker for the ten newest individual orders across clubs, positioned between overall total and the search toolbar.
- Ticker shows each order's club and quantity regardless of status; a club may appear more than once. Aggregate leaderboard summaries remain separate and unchanged.
- Added accessible screen-reader text and duplicate visual content for continuous ticker motion.
- Hid the scrollbar while retaining horizontal overflow/swipe support; added hover pause and reduced-motion handling.
- Removed individual club pill/card styling and gave the encompassing ribbon a pale gold background.
- Removed inter-order dot separators and marked only the first/latest approved order with a small rose square; phone widths show the marker without the text label.
- Removed the duplicated second list and restored automatic scrolling using the single list; it remains horizontally swipeable/scrollable and honors reduced-motion preferences.
- Merged current `origin/staging` at `911b826` into the feature branch in merge commit `ba215bf` after aborting the older merge at `f53a503` with user authorization.
- Staging's ILU donation pages, payment details UI, expanded fundraising/order API integration, metadata/navigation changes, and included backup files are now in the feature branch.

## Pending Work

- No additional staging integration is pending through `911b826`.
- Do not push the merge or deploy unless separately requested.
- Confirm with the backend owner whether the unfiltered fundraising-items fallback can expose cross-tenant items; verify backend authorization and tenant scoping before public rollout.

## Locked Decisions

- The ticker shows the latest ten `APPROVED` individual orders overall, not one order per club or cumulative club totals; repeated clubs are allowed. Source: user's clarification and supplied API response example.
- The ticker is on the leaderboard order-status page only; source: implementation scope and changed-file history.
- Keep work scoped to `codex/ilu-latest-orders-ribbon`; this branch now includes staging through `911b826`. No push, PR, or deployment is authorized by this request.

## Data Flow

- **VERIFIED FROM REPOSITORY:** Page initialization, its existing 10-second interval, manual refresh, and cross-tab order event call `loadOrderStatus`. That function calls `fetchOrderStatusApi()` and stores the response in page state. The ticker derives from `data.latestClubOrders`, which contains only `APPROVED` orders sorted by descending `order_date`/order-number; it selects the first ten and displays each order's club and quantity. No per-order submit or mutation flow is involved in this ribbon.
- **VERIFIED FROM REPOSITORY:** `fetchOrderStatusApi()` now requests the status aggregate and `ORDER_BY_ORGANIZATION_URL` with tenant and fundraising query values, maps non-initiated organization aggregates into summaries, and the page continues to poll every 10 seconds and refresh on cross-tab order events.
- **VERIFIED FROM REPOSITORY:** Donation page fetches fundraising items, submits cash/commodity donations through `submitDonationApi`, and displays static payment/QR details after submission. No actual donation was submitted during validation.
- **UNVERIFIED:** Donation fundraising fallback retries `FUNDRAISING_ITEMS_URL` without a tenant query when the tenant-filtered call returns no items/fails; whether the endpoint restricts that fallback server-side is unknown. Backend tenant enforcement, authorization, payload validation, and donation history behavior were not audited.

## API Flow

- `fetchOrderStatusApi()` status endpoint request — **REQUIRED** for overall order totals; includes configured tenant and fundraising query values, cache disabled.
- `fetchOrderStatusApi()` order-by-organization endpoint request — **REQUIRED** for per-organization totals; fetched in parallel with status and limited to 500 records at offset zero.
- The same order-by-organization response also supplies nested individual orders; the ticker filters to exact `APPROVED` status, flattens those records, and does not add an API call. `order_date` and numeric `order_number` suffix are used to order records; monotonic sequence semantics are observed but not documented by the backend.
- `fetchFundraisingItemsApi()` tenant-filtered GET — **REQUIRED** for donation commodity choices; if it yields no items or fails, a tenantless fallback GET is **CONDITIONAL**. Verify backend tenant scoping before public rollout.
- `submitDonationApi()` POST — **REQUIRED** only when donor submits; donation write/auth/idempotency behavior was not runtime-tested.
- 10-second polling and cross-tab event-triggered refreshes — **REQUIRED by existing page behavior** to keep the displayed board current; they call the same existing fetch function. They are not separate APIs introduced by the ribbon.
- No calls were removed or combined as part of ribbon styling.

## Database / Migration Impact

**NO DATABASE OR MIGRATION CHANGE VERIFIED.** The staging merge diff has no database migration/schema files. API data contract changes exist in `src/lib/iluService.ts`; the backend/schema deployment state is outside this repository and was not checked.

## Security / Auth / Tenant Impact

Staging added public donation UI/API client calls with tenant/fundraising data and organization security-code handling. The tenantless fundraising fallback is a **B — SHOULD VERIFY** risk until backend scoping is confirmed. Backend authorization, security-code enforcement, tenant isolation, and donation POST validation were not independently audited.

## Concurrency / Transaction / Idempotency

The leaderboard retains an in-flight request guard, queued refresh behavior, 10-second polling, and cross-tab refresh. Donation POST idempotency and backend transaction behavior were not verified; no donation write was exercised.

## Tests / Validation Actually Run

- `pnpm exec tsc --noEmit --incremental false` — passed after merge; exit 0.
- `pnpm build` — passed after merge; compiled all routes and skipped linting. It emitted outdated Browserslist database warnings.
- HTTP GET smoke checks returned 200 for `/ilu/order-status`, `/ilu/donate`, `/donate`, `/donation`; donation submission, payment, responsive viewports, and live API authorization were not tested.
- `git diff --check HEAD^1 HEAD` reported a trailing blank line in `src/app/ilu/donate/page.tsx`.
- No automated Jest test command was run.

## Known Problems / Risks

- **B — SHOULD VERIFY:** Donation fundraising item fallback omits tenant query. Confirm server-side tenant restrictions before public use; this was merged from staging, not changed locally.
- **B — SHOULD VERIFY:** Donation creation authorization, security-code enforcement, validation, idempotency, and payment reconciliation were not tested against backend behavior.
- **D — INFORMATIONAL:** `src/app/ilu/donate/IluDonatePageClient.tsx.bak` and `src/lib/iluService.ts.bak` are included in staging and therefore in the merge; they were not removed.
- **D — INFORMATIONAL:** Branch has no configured upstream. The feature branch remote was not queried, and no push was done.

## Regression / Old Flow Risk

- Existing order submission/status flows were merged together with staging's updated donation and API code; typecheck/build passed, but user workflows were not end-to-end exercised.
- The ribbon retains horizontal overflow/swipe behavior and adds single-list auto-scroll. Aggregate leaderboard filtering remains unchanged; the ticker excludes non-`APPROVED` nested orders, allows duplicate clubs, and never renders duplicated list entries.
- Before public rollout, test donation organization/individual and cash/commodity flows with authorized backend test data, including tenant filtering, security-code enforcement, server validation, repeat submission, and error responses.

## Documentation Status

The ticker data flow changed to use existing nested order entries. Same-day ordering by numeric order-number suffix is observed in staging but not documented by the backend. The merge also added donation routes. Backend security/tenant details remain unverified. The handoff itself is local-only.

## Exact Next Safe Step

Run the requested static validation and inspect the local ticker with the provided API response shape. Confirm with the backend owner that numeric order-number suffixes reflect same-day creation order. Keep the existing refresh/API configuration; do not push or deploy without explicit authorization.

## Do Not Touch

- Do not modify sibling repositories in `D:\work\raihsoft-web`.
- Do not change main/staging branches, backend/API behavior, tenant settings, migrations, or production data for this task.
- Do not stage or commit `CODEX_HANDOFF.md` unless the user explicitly asks.
- Preserve any later dirty work; never reset, clean, stash, restore, or switch branches destructively.

## Resume Checklist

1. Read applicable `AGENTS.md` instructions and this `CODEX_HANDOFF.md` completely.
2. Verify the repository root, branch, worktree, and HEAD.
3. Run `git status --short --branch`; inspect staged, unstaged, and untracked changes and relevant diffs.
4. Preserve all dirty work and check each material handoff claim against the current source and Git state.
5. Report contradictions or stale claims; repository evidence takes precedence.
6. Continue only the confirmed current task and its established authorization boundary.
