# 01 — Segment Data Flow & The Competing Signals

This document explains how a segment value travels from its source of truth to a rendered
pixel, and — most importantly — documents the **inconsistencies** between the various
signals and helper functions. These inconsistencies are the root cause of most
segment-related bugs and the main risk surface for the MidMarket launch.

## The full pipeline

| Stage | Where | Representation |
|-------|-------|----------------|
| 1. Source | Salesforce `UltimateParentAccountSegment` picklist; Provider-Reference strategics | Strings: `"Local"`, `"Large Provider Group"`; strategics → HealthSystem |
| 2. Classification | `provider-grouping` Cron + StrategicUpdater | `OrganizationType` enum `{ Local, LargeProviderGroup, HealthSystem }` |
| 3. Storage (authority) | provider-grouping DynamoDB (`OrganizationDto.OrganizationType`) | enum stored as **string name** via `EnumConverter` |
| 4. API exposure | provider-grouping Plinth Web API (`service.yaml` enum) | web-type `OrganizationType` (string-serialized) |
| 5. Monolith mapping | `ProviderAccountSegmentService` | monolith `AccountSegment` enum + a **SQL table** (`ProviderAccountSegment`, the SQL is treated as source of truth) |
| 6. Bootstrap emission | `ProviderPageBootstrapService` → `PracticeBootstrapDetails` | `account_segment: string`, `is_enterprise_practice: bool` |
| 7. Frontend consumption | `window.ZdBootstrapNavbarInfo` / `window.ZdBootstrapPracticeDetails` / page props | string + bool |
| 8. Rendering | dozens of independent call sites | branch on string OR bool |

### Important subtlety at stage 5: SQL is the source of truth, not POGS

The monolith's `ProviderAccountSegmentService.GetAccountSegment(providerId)` reads a SQL
table **first**. Only if no SQL row exists does it consult provider-grouping (POGS) and then
fall back to `Local`. **Consequence:** simply changing the provider-grouping classification
is not enough — MidMarket practices need their SQL `ProviderAccountSegment` rows written
(`AccountSegmentId = 4`), or the bootstrap will keep returning the old segment.

## The signals the frontend actually receives

The bootstrap delivers **multiple, independent** fields. They are NOT computed from each
other on the frontend:

| Field | Type | Where read | Notes |
|-------|------|-----------|-------|
| `account_segment` | string | `ZdBootstrapNavbarInfo`, `ZdBootstrapPracticeDetails`, page props navbar data | The raw segment name. Some apps read it off `NavbarInfo`, others off `PracticeDetails` — **two different bootstrap objects carrying the same field** |
| `is_enterprise_practice` | bool | `ZdBootstrapPracticeDetails`, page props | In the monolith = `(LargeProviderGroup OR MidMarket)` gated by AB flag — **excludes HealthSystem** |
| `is_strategic_practice` | bool | `ZdBootstrapPracticeDetails`, page props | Separate concept; correlated-but-not-equal to enterprise |
| `is_health_system` | bool | page props practice (frontend-monorepo PDWA) | Yet another separate boolean |

> ⚠️ **Two bootstrap objects:** In several apps, the dashboard banner code reads
> `window.ZdBootstrapPracticeDetails.account_segment` while sibling code reads
> `window.ZdBootstrapNavbarInfo.account_segment`. Both must deliver `MidMarket`
> consistently or behavior will split within the same app.

## The competing "is this enterprise?" definitions

There is **no shared definition** of "enterprise". Each of the following is maintained by
hand, and they do not agree on edge cases:

### A. provider-fe-monorepo — `isEnterprisePractice()` (allowlist)
`shared/core/src/utils/accountSegmentUtils.ts:12-17`
```ts
export const isEnterprisePractice = (accountSegment?: string): boolean =>
    accountSegment === AccountSegment.HealthSystem ||
    accountSegment === AccountSegment.LargeProviderGroup;
```
→ Returns **false** for MidMarket. The doc comment explicitly notes "a future MidSizeGroup
segment wouldn't automatically get enterprise badge behavior."

### B. provider-fe-monorepo — `UniversalBanner.isLocalPractice()` (inline negation)
`shared/core/src/components/UniversalBanner/UniversalBanner.tsx:27-43` — a **separate**
inline implementation that returns true unless the segment is exactly `HealthSystem` or
`LargeProviderGroup`. → MidMarket = **Local**.

### C. provider-fe-monorepo — settings `isLocalPractice()` (another inline negation)
`apps/settings/src/pages/settingsPages/providersAndStaffPageV2/utils/index.ts:10-14` — a
**third** copy of the negation, reading `ZdBootstrapPracticeDetails`. → MidMarket = **Local**.

### D. provider-fe-monorepo — dashboard `isLocalPractice()` (a fourth copy)
`apps/dashboard/src/components/Shared/utils/dashboardUtils.ts:47-51` — negation reading
`ZdBootstrapPracticeDetails`. → MidMarket = **Local**.

### E. frontend-monorepo — `ENTERPRISE_SEGMENTS` array (allowlist)
`packages/utils-browser/src/useShouldShowHomeNewBadge.ts:4`
```ts
const ENTERPRISE_SEGMENTS = ['HealthSystem', 'LargeProviderGroup'];
```
→ MidMarket **excluded** = Local-like.

### F. monolith — `GetIsEnterprisePractice()` (bootstrap emission)
```csharp
// emitted as is_enterprise_practice
return featureFlagOn(ShouldBootstrapIsEnterprise) &&
       (accountSegment == LargeProviderGroup || accountSegment == MidMarket);
```
→ MidMarket **included**, but **HealthSystem excluded**, and gated by AB flag.

> ⚠️ **A, B, C, D, E include HealthSystem as enterprise; F (the boolean the FE consumes)
> does not, and F includes MidMarket while A–E do not.** So `is_enterprise_practice` (the
> bool) and `isEnterprisePractice(account_segment)` (the FE allowlist) can disagree for the
> same practice. Any feature that mixes the two will behave inconsistently for MidMarket.

## Two gating styles, decoupled

1. **Segment-string checks** — `=== 'Local'`, `=== 'HealthSystem'`, or the allowlist/denylist
   helpers above. MidMarket behavior is determined by FE code and is *predictable* (almost
   always "Local-like", except `=== 'HealthSystem'` sites where MidMarket sits on the
   non-HealthSystem side).
2. **Backend-boolean checks** — `is_enterprise_practice`, `is_strategic_practice`,
   `is_health_system`. MidMarket behavior here is determined **entirely by the backend** —
   the FE just consumes the bool. These require coordinating with the bootstrap/BE owners.

## Highest-risk exact-match sites

`=== 'Local'` exact-match sites silently push MidMarket onto the **non-Local (enterprise)**
branch. These are the most likely to misbehave because the default goes the "wrong" way
(toward enterprise) rather than the usual "Local" default:

- `apps/settings/src/gql/gqlHelper.ts:73-80` — SKU enrollment fetch (skipped for non-Local)
- `apps/settings/.../PartnerSyndicationFeedsSection.tsx:65-97` — "Book from Google" toggle auto-activated for non-Local
- `apps/settings/.../billingSettings/BillingSettingsContainer.tsx:134-140` — empty-enrollment error suppressed for non-Local

See [`03-frontend-provider-fe-monorepo.md`](03-frontend-provider-fe-monorepo.md) for details.
