# 04 — Frontend Rendering: `frontend-monorepo`

Every page/component in `frontend-monorepo` whose **rendering/behavior** differs by the
provider account segment. This is a separate monorepo from `provider-fe-monorepo`.

**Headline:** account-segment rendering lives in essentially **one webapp —
`provider-dashboard-web-app` (PDWA)**. Two others (`provider-inbox`, `provider-calendar`)
consume the segment only to gate a "New" badge via a shared hook. Everything else is
type-only, a dev mock, or — for the patient-web-app "Health Systems" pages — **completely
unrelated to account segment** (see the disambiguation at the end).

## Summary table

| # | File | Feature / Webapp | Condition | What differs | FE/BE | MidMarket default |
|---|------|------------------|-----------|--------------|-------|-------------------|
| 1 | `packages/utils-browser/src/useShouldShowHomeNewBadge.ts:4,17-18` | "Set Home as default" New badge (shared; inbox + calendar) | `ENTERPRISE_SEGMENTS.includes(accountSegment)` where array = `['HealthSystem','LargeProviderGroup']` | enterprise may fetch homepage setting & show badge | FE | **Local** (no badge) |
| 2 | `webapps/provider-inbox/.../InboxPageContainer.tsx:78-85` | Inbox Home badge host | passes `account_segment` to #1 | (delegates) | FE | (delegates) |
| 3 | `webapps/provider-calendar/.../HomePage.tsx:156-158` + `hooks/useShouldShowHomeNewBadge.ts` | Calendar Home badge host | passes `account_segment` to #1 | (delegates) | FE | (delegates) |
| 4 | `webapps/provider-dashboard-web-app/.../DashboardHeaderActions.tsx:69-73` | PDWA "Manage spend" button | `!flag \|\| getAccountSegment() !== 'HealthSystem' \|\| isInternalUser` | flag on → HealthSystem (external) lose Manage Spend | FE | **keeps** button |
| 5 | `webapps/provider-dashboard-web-app/.../SpendBreakdown/index.tsx:32-33,145` | PDWA Spend Breakdown banners | `isHealthSystem = account_segment === 'HealthSystem'`; render `(isInternalUser \|\| !isHealthSystem)` | HealthSystem (external) hide spend banners | FE | **shows** banners |
| 6 | `webapps/provider-dashboard-web-app/.../BookingsBreakdown/index.tsx:84-85,548` | PDWA Bookings Breakdown banners | same `=== 'HealthSystem'` pattern | HealthSystem (external) hide banners | FE | **shows** banners |
| 7 | `webapps/provider-dashboard-web-app/.../SearchStatusScore/index.tsx:38-43` (+ CardHeader, ProviderStatusRow, EmptyView, SingleProviderView) | PDWA Search Status / Score card | `is_enterprise_practice === true \|\| is_strategic_practice === true` | enterprise/strategic: bookability "Search status"; others: 0-100% "Zocdoc Search Score" — different title, data source, tooltip vs modal, row UI | FE (BE bools) | depends on BE bools |
| 8 | `webapps/provider-dashboard-web-app/.../SyncedCalendarNoAvailability/SyncedCalendarNoAvailabilityBanner.tsx:71-74` | PDWA Synced Calendar no-availability modal | `is_enterprise_practice === true && !MID_MARKET_PRACTICE_IDS.has(practiceId)` | enterprise (excl. mid-market) get enterprisesupport@ email; others get generic contact link | FE (bool + hardcoded ID list) | generic link |
| 9 | `webapps/provider-dashboard-web-app/.../BookingsBreakdown/utils/shouldShowSpendBanner.ts:6-15` | PDWA spend banner gating | `isInternalUser \|\| (FullAdmin && !is_strategic_practice) \|\| Billing` | strategic FullAdmins (non-internal/Billing) excluded | FE (BE bool) | depends on BE bool |
| 10 | `webapps/provider-dashboard-web-app/.../appointment-report/utils/accessChecks.ts:128-145` | PDWA appointment dispute actions | `isHealthSystem = practice.is_health_system; if (isHealthSystem && !isInternal) return false` | HealthSystem (external) can't dispute | FE (BE bool) | allowed |
| 11 | `webapps/provider-dashboard-web-app/src/config/ab/selector.ts:43-46` | PDWA AB plumbing | `SHOULD_HIDE_MANAGE_SPEND_TAB_FROM_HEALTH_SYSTEM_USERS` | defines the experiment for #4 | FE | n/a |

## Key files

### 1. The shared enterprise-grouping constant (highest leverage)
`packages/utils-browser/src/useShouldShowHomeNewBadge.ts:4`
```ts
const ENTERPRISE_SEGMENTS = ['HealthSystem', 'LargeProviderGroup'];
```
A "New" badge on the Home nav, tied to the enterprise rollout where enterprise practices can
set provider Home as their default landing page. Only enterprise segments fetch
`/api/provider/v1/settings/homepage` and may show the badge. **MidMarket is not in the array →
Local behavior.** This is the single highest-leverage constant for segment grouping in the
repo. Consumers `provider-inbox` (#2) and `provider-calendar` (#3) just pass `account_segment`
through to this hook.

### Helper
`webapps/provider-dashboard-web-app/src/utils/util.ts:40-42`
```ts
export const getAccountSegment = () => getPagePropsNavbarData()?.account_segment;
```

### 4. Manage Spend header button — `DashboardHeaderActions.tsx:69-73`
When the AB flag `SHOULD_HIDE_MANAGE_SPEND_TAB_FROM_HEALTH_SYSTEM_USERS` is on, external
HealthSystem users lose the "Manage spend" button. MidMarket `!== 'HealthSystem'` → keeps it.

### 5/6. Spend & Bookings Breakdown banners
Both compute `isHealthSystem = account_segment === 'HealthSystem'` and render the `SpendBanners`
block only for `(isInternalUser || !isHealthSystem)`. MidMarket → banners shown.

### 7. Search Status / Score card (most complex divergence)
`SearchStatusScore/index.tsx:38-43`:
```ts
const isEnterpriseOrStrategicPractice =
    getPagePropsNavbarData()?.is_enterprise_practice === true ||
    getPagePropsNavbarData()?.is_strategic_practice === true;
```
Threaded through CardHeader/ProviderStatusRow/EmptyView/SingleProviderView. Differences:
- **Data source:** enterprise/strategic → `useBookabilityStatus`; others → `useSearchabilityScore`
- **Title:** "Search status" vs "Zocdoc Search Score"
- **Info affordance:** hover tooltip vs clickable info button → `SearchScoreInfoModal`
- **Row right section:** bookable/not-bookable status tag vs percentage progress bar

This branches on the **OR of two BE bools** (not `account_segment`). MidMarket outcome depends
entirely on how the BE computes `is_enterprise_practice`/`is_strategic_practice` for MidMarket.
(Per [`02-backend-lifecycle.md`](02-backend-lifecycle.md), the monolith currently sets
`is_enterprise_practice = LargeProviderGroup || MidMarket` — so MidMarket would likely get the
**bookability "Search status"** view here.)

### 8. Synced Calendar no-availability modal — the existing MidMarket carve-out ⭐
`SyncedCalendarNoAvailabilityBanner.tsx:71-74`:
```ts
isEnterprisePractice={
    getPagePropsNavbarData()?.is_enterprise_practice === true &&
        !MID_MARKET_PRACTICE_IDS.has(practiceId)
}
```
Modal (`SyncedCalendarNoAvailabilityModal.tsx:78-99`): enterprise → "contact our integration
support team at enterprisesupport@zocdoc.com"; else → generic "please contact us" link to
`/provider/config/contact`.

The `MID_MARKET_PRACTICE_IDS` set comes from
`SyncedCalendarNoAvailability/midMarketPracticeIds.ts` + `midMarketPracticeIds.json` — a
**hardcoded snapshot of 1,671 practice IDs** from a Snowflake query (header comment):
```
SELECT DISTINCT(m.PRACTICE_ID) … WHERE t.TERRITORY__C ILIKE 'MM %'
```
**This is the only place MidMarket is treated as a first-class concept today, and it does so
via a stale static JSON.** When `account_segment === 'MidMarket'` ships from the bootstrap,
replace `!MID_MARKET_PRACTICE_IDS.has(practiceId)` with a segment check (e.g.
`account_segment !== 'MidMarket'`) and delete the JSON + loader. **#1 cleanup target.**

### 9/10. Other boolean-driven branches
- `shouldShowSpendBanner.ts:6-15` — excludes strategic FullAdmins from spend banners (uses
  `is_strategic_practice`).
- `appointment-report/utils/accessChecks.ts:128-145` — external HealthSystem users can't dispute
  appointments (uses `is_health_system`, a **different** field read off `getPagePropsPractice()`).

## Type-only / mocks (informational)

- `webapps/scheduling-web-app/src/types/ZdBootstrapTypes.ts:7,33` — the **canonical union**
  `type PracticeAccountSegment = 'Local' | 'LargeProviderGroup' | 'HealthSystem'`. Add
  `'MidMarket'` here. Type-only; no runtime consumers in scheduling-web-app.
- `provider-configuration-web-app/src/types/bootstrapNavBarDataTypes.ts:45-47` and
  `intake-settings-web-app/src/types/bootstrapDataTypes.ts:34-36` declare the fields as loose
  `string?`/`boolean?` with **no runtime consumers** — MidMarket passes through harmlessly (and
  silently, since they aren't typed to the union).
- Dev mocks: `*/__api__/cswhApi.ts` (inbox/calendar/PDWA) set `account_segment: 'Local'`;
  `provider-calendar/.../mocks/mockBootstrapData.ts:247-249` sets `account_segment: 'STANDARD'`
  (a stale value not in the enum); `HomePage-story.tsx:383` overrides to `'HealthSystem'`.

## ⚠️ Disambiguation: patient-web-app "Health Systems" pages are NOT account segment

The patient-facing "Health Systems" feature is a **marketing/SEO directory**, unrelated to the
provider `account_segment` model. Confirmed:
- `webapps/patient-web-app/.../PageHeaderV2/components/HealthSystemsContainer/index.tsx:22-34` —
  a hardcoded array of six brand logos (MedStar, Mount Sinai, Tufts, Montefiore, SCL Health,
  MemorialCare), "We're trusted by top health systems." Local `type HealthSystem = {name; icon}`
  is unrelated to the provider segment enum.
- `Home/components/HealthSystemsPanel/*`, `Shared/Homepage/assets/js/HealthSystems.tsx`,
  `packages/shared-components/src/HealthSystemsPanel/*`, `packages/zocdoc-partners/src/HealthSystems.tsx`
  — marketing logo components.
- Header "Enterprise" links (`packages/header/...`) are static marketing URLs to
  `/about/enterprise/`, not segment-driven.

**Do not touch these for the MidMarket account-segment launch.**

## Key takeaways (frontend-monorepo)

1. **`ENTERPRISE_SEGMENTS`** in `utils-browser` is the one constant to decide on. By default
   MidMarket is excluded → Local-like Home badge behavior.
2. **`=== 'HealthSystem'` sites (#4, #5, #6)** all put MidMarket on the non-HealthSystem side →
   same UI as Local/LPG. Confirm that's desired.
3. **Boolean-driven branches (#7, #8, #9, #10)** are backend-decided; the MidMarket outcome
   depends on how the bootstrap computes `is_enterprise_practice`/`is_strategic_practice`/
   `is_health_system`. Coordinate with bootstrap owners.
4. **`midMarketPracticeIds.json` (1,671 IDs)** is the top cleanup item once the bootstrap
   delivers the real segment.
5. Only `scheduling-web-app` carries the **typed union**; other webapps use `string?`, so
   MidMarket flows untyped and won't be caught at compile time — a coverage gap.
