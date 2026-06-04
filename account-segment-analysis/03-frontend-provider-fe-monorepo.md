# 03 — Frontend Rendering: `provider-fe-monorepo`

Every page/component/hook/util in `provider-fe-monorepo` whose **rendering or behavior**
differs by account segment. Apps covered: `shared/core`, `shared/mini-front-end`,
`apps/settings`, `apps/dashboard`, `apps/provider-home-webapp`, `apps/spo-webapp`,
`apps/phi-safe`, `apps/synchronizer-webapp`.

> **Default-behavior key:** unless noted, a new `MidMarket` segment falls into the **Local**
> branch (the allowlists exclude it / the `isLocalPractice` negations include it). The
> exceptions are the `=== 'Local'` exact-match sites (MidMarket → enterprise branch) and the
> `=== 'HealthSystem'` site (MidMarket → non-HealthSystem branch).

## Summary table

| # | File | Feature | Condition | What differs | FE/BE | MidMarket default |
|---|------|---------|-----------|--------------|-------|-------------------|
| 1 | `shared/core/.../accountSegmentUtils.ts:12-17` | `isEnterprisePractice` allowlist | `=== HealthSystem \|\| === LargeProviderGroup` | the canonical enterprise gate | FE | **Local** (false) |
| 2 | `shared/core/.../UniversalBanner.tsx:27-71` | Universal alert banner | inline `isLocalPractice()` | Local: sees all alerts (minus one); Enterprise: only 5 allowlisted alert types | FE | **Local** |
| 3 | `shared/core/.../NavbarMezzified.tsx:74-111` | Navbar "Home" New badge | `isEnterprisePractice(accountSegment)` + exp | only enterprise fetch homepage setting & can show badge | FE (+BE value) | **Local** (no badge) |
| 4 | `shared/core/.../navbarInfoUtils.ts:80-86` | segment derivation | fallback `is_enterprise_practice ? HealthSystem : undefined` | coerces bool→HealthSystem when string absent | FE | passes string through |
| 5 | `apps/settings/.../searchabilityScore/utils.ts:3-13` | Searchability Score | `is_enterprise_practice \|\| is_strategic_practice` (negated) | enterprise/strategic don't get the score module | FE (BE bools) | depends on BE bool |
| 6 | `apps/settings/src/gql/gqlHelper.ts:73-80` | SKU enrollment fetch | `account_segment === 'Local'` | only Local fetches SKU mappings | FE | **enterprise** (skips fetch) ⚠️ |
| 7 | `apps/settings/.../PartnerSyndicationFeedsSection.tsx:65-97` | "Book from Google" toggle | `account_segment === 'Local'` | non-Local auto-treated as activated | FE | **enterprise** ⚠️ |
| 8 | `apps/settings/.../BillingSettingsContainer.tsx:134-140` | Billing empty-enrollment error | `account_segment === 'Local'` | only Local treats empty enrollments as error | FE | **enterprise** ⚠️ |
| 9 | `apps/settings/.../providersAndStaffPageV2/utils/index.ts:10-14` | `isLocalPractice()` helper | inline negation | drives #10 | FE | **Local** |
| 10 | `apps/settings/.../guidedAddOnPage/AddOnPageContainer.tsx:89-92` | Guided Add-On steps | `!isPrefillFlowEnabled && isLocalPractice()` | Local gets draft-profile steps | FE | **Local** (draft flow) |
| 11 | `apps/settings/.../fetchProviderProfileSettings.ts:461-471` | Bookability fetch | `is_strategic_practice` + searchability | strategic skips bookability fetch | FE (BE bool) | depends on BE bool |
| 12 | `apps/dashboard/.../dashboardUtils.ts:47-51` | `isLocalPractice()` helper | inline negation | drives #13 | FE | **Local** |
| 13 | `apps/dashboard/.../PracticeAlertBannerBoss.tsx:32,42-46` | Dashboard practice banners | `isLocalPractice()` → `is_local` query param | BE returns different banner by `is_local` | hybrid | **Local** banner set |
| 14 | `apps/dashboard/.../AppointmentTableRow.tsx:132-133,385` | Appointment "Dispute" control | `(isInternalUser \|\| !isHealthSystem)` | HealthSystem (external) hides Dispute | FE | **shows** Dispute |
| 15 | `apps/provider-home-webapp/.../HomePageContainer.tsx:241-246` | Provider Home enterprise view | `isEnterprisePractice(accountSegment) && isEnterpriseP0On` | master switch for enterprise homepage + extra fetches | FE (+exp) | **Local** homepage |
| 16 | `apps/provider-home-webapp/.../HomePageView.tsx:414,426,503` | Home layout | `shouldShowEnterpriseView` | enterprise: ProviderOverview + set-homepage banner; Local: ToDo/ActiveTasks/Optimization/ProductRecommendation | FE | **Local** layout |
| 17 | `apps/provider-home-webapp/.../MezzifiedHeader.tsx:45` | Home header | `!shouldShowEnterpriseView` | enterprise hides "Manage products" + "Get support" | FE | shows both (Local) |
| 18 | `apps/provider-home-webapp/src/hooks/useBobBookingLinkEnabled.ts:61-84` | Book-on-Behalf link onboarding | `isLocal = !isEnterprisePractice(accountSegment)` | only Local auto-inserts BoB entity flag (write side-effect) | FE | **Local** → auto-enrolled ⚠️ |

⚠️ = behavior goes toward the **enterprise** side for MidMarket by default (riskier), or has a
**write side-effect**.

---

## shared/core

### 1. `isEnterprisePractice` — the canonical allowlist
`shared/core/src/utils/accountSegmentUtils.ts:12-17` — strict equality to HealthSystem or
LargeProviderGroup. The single most important place to update if MidMarket should be
"enterprise". Comment explicitly says new segments must be added intentionally.

### 2. UniversalBanner — alert filtering
`shared/core/src/components/UniversalBanner/UniversalBanner.tsx:27-71`. Uses its own inline
`isLocalPractice()` (NOT the shared util). Enterprise practices see only a 5-item allowlist:
`SpendCapReached`, `PracticeIsSpendLocked`, `UpdatedUserAgreement`, `ManageOpenProviders`,
`HighNumberOfPatientCancellations`. Local practices see all alerts (minus
`MarketplaceFeedMappingDisabled` when they have a new-application provider).
MidMarket → `isLocalPractice()` true → **Local banner behavior** (all alerts).

### 3. NavbarMezzified — "Home" New badge
`shared/core/src/components/TopNavbar/navbar/NavbarMezzified.tsx:67-111`. Only when
`isEnterprisePractice(accountSegment)` AND experiment `provgro_should_show_home_enterprise_p0`
is `on` AND backend homepage setting != PracticeHome does the "New" `StatusTag` show on the
Home nav item. MidMarket → not enterprise → no fetch, no badge.

### 4. navbarInfoUtils — segment derivation
`shared/core/src/components/TopNavbar/utils/navbarInfoUtils.ts:80-86`:
```ts
accountSegment:
    navbarInfo.account_segment ??
    window.ZdBootstrapPracticeDetails?.account_segment ??
    (navbarInfo.is_enterprise_practice ? AccountSegment.HealthSystem : undefined),
```
If the BE sends `account_segment: 'MidMarket'` it passes through unchanged. But if the BE only
sends the bool without the string, MidMarket cannot be represented — it collapses to
`HealthSystem` or `undefined`. Flag for the BE/FE contract.

## apps/settings

- **#5 Searchability Score** (`searchabilityScore/utils.ts:3-13`): uses the BE bools
  `is_enterprise_practice` / `is_strategic_practice` (NOT the allowlist). Enterprise/strategic
  don't get the module and skip the bookability fetch. MidMarket outcome = whatever the BE sets
  those bools to.
- **#6 SKU enrollment fetch** (`gql/gqlHelper.ts:73-80`): `account_segment === 'Local'` —
  only Local queries SKU mappings; everyone else returns empty. ⚠️ MidMarket `!== 'Local'`
  → **skips fetch** (enterprise behavior). If MidMarket has SKU enrollments, this is a bug.
- **#7 "Book from Google" toggle** (`PartnerSyndicationFeedsSection.tsx:65-97`):
  `account_segment === 'Local'` — non-Local auto-activated. ⚠️ MidMarket → auto-activated.
- **#8 Billing empty-enrollment error** (`BillingSettingsContainer.tsx:134-140`):
  `account_segment === 'Local'` — only Local treats empty enrollments as an error (tabs hidden).
  ⚠️ MidMarket → no error on empty.
- **#9/#10 Guided Add-On draft profile** (`providersAndStaffPageV2/utils/index.ts:10-14` +
  `guidedAddOnPage/AddOnPageContainer.tsx:89-92`): Local practices get the draft-profile path
  (MultiNpi + ProviderSelection steps, skip NPI). MidMarket → `isLocalPractice()` true → gets
  the Local draft-profile flow. (Note the sibling `ProvidersAndStaffPageContainer.tsx:170`
  computes draft mode purely from the experiment with **no** segment check — the two entry
  points diverge.)
- **#11 Bookability fetch** (`fetchProviderProfileSettings.ts:461-471`): keys off
  `is_strategic_practice` (independent of segment).

## apps/dashboard

- **#12/#13 Practice alert banners** (`dashboardUtils.isLocalPractice` →
  `PracticeAlertBannerBoss.tsx:32,42-46`): FE computes `is_local` and passes it as a query
  param; the **backend** decides which banner to return (Inactive Providers / No Availability /
  Account Needs Attention / Cancellation Cap). MidMarket → `is_local = true` → Local banner set.
  Note: reads `ZdBootstrapPracticeDetails.account_segment` (a different object than #14).
- **#14 Appointment "Dispute" control** (`AppointmentTableRow.tsx:132-133,385`):
  `(isInternalUser || !isHealthSystem) && isActiveFeePerBookingUser && isAllowedRole()`. The
  **only** `=== 'HealthSystem'` site here. HealthSystem (external) hides Dispute;
  LargeProviderGroup and Local show it. MidMarket → `!isHealthSystem` true → **shows** Dispute.
  Reads `ZdBootstrapNavbarInfo.account_segment`.

## apps/provider-home-webapp

Central concept: `shouldShowEnterpriseView = isEnterprisePractice(accountSegment) && isEnterpriseP0On`
(`HomePageContainer.tsx:241-246`), experiment `provgro_should_show_home_enterprise_p0` (default off).

- **#15 master switch / extra fetches**: when true, also fires `loadProviderOverview`
  (multi-practice provider counts) and `loadHomepageSetting`. MidMarket → false → standard/Local
  homepage, both fetches skipped.
- **#16 layout** (`HomePageView.tsx:414,426,503`): enterprise shows `ProviderOverviewModule`
  + set-homepage banner; Local shows ToDo/ActiveTasks/Optimization + `ProductRecommendationModule`.
  MidMarket → Local layout. (`ProviderOverviewModule` itself does not branch internally.)
- **#17 header** (`MezzifiedHeader.tsx:37,45`): enterprise hides "Manage your products" + "Get
  support"; Local shows them. MidMarket → shows both.
- **#18 Book-on-Behalf onboarding** (`hooks/useBobBookingLinkEnabled.ts:61-84`):
  `isLocal = !isEnterprisePractice(accountSegment)`. Only Local logs experiment assignments and
  auto-inserts `BOB_BOOKING_LINK_ENTITY_FLAG` via GraphQL mutation when the onboarding
  experiment is on. ⚠️ MidMarket → `isLocal = true` → **auto-enrolled with a persisted entity
  flag** (a write side-effect — review with product).

### Verified NOT segment-branched (ruled out)
PerformanceModule sub-components (`PerformanceModule.tsx`, `BookingViewV2.tsx`,
`MezzBookingsView.tsx`, `MezzReviewsView.tsx`, `ExplorePerformanceDashboardLink.tsx`) receive
`isEnterpriseView`/`accountSegment` props but use them **only** in `v2AdditionalProperties` for
analytics; rendering branches on the `provider_performance_enable_performance_view_v2`
experiment, not segment. `thankYou/index.tsx:60` "Enterprise" content is driven by a URL query
param `type === 'ent'`, not segment.

## spo-webapp / phi-safe / synchronizer-webapp / mini-front-end

No runtime segment branches. Matches are:
- **Type declarations only:** each app's `src/types/window.d.ts` declares
  `is_enterprise_practice` and `account_segment?`. `spo-webapp/src/types/window.d.ts:77` also
  declares `type PracticeAccountSegment = 'Local' | 'LargeProviderGroup' | 'HealthSystem'` —
  this literal union would need `'MidMarket'` added.
- **Dev/mock plumbing:** `*/localhostBootstrapSetup.ts`, `shared/*/bootstrapUtils/localhostSetup.ts`.
- `mini-front-end` renders `UniversalBanner` and `NavbarMezzified` from shared/core, so it
  inherits behaviors #2 and #3 transitively but has no segment logic of its own.

## Cross-cutting risks (provider-fe-monorepo)

1. **Four hand-maintained "is enterprise/local?" definitions** (#1 allowlist + the inline
   negations in #2, #9, #12) must be updated together; they all currently bucket MidMarket as
   Local.
2. **`=== 'Local'` exact-match sites (#6, #7, #8)** are highest-risk: MidMarket silently takes
   the **non-Local (enterprise)** branch.
3. **Two bootstrap objects** (`ZdBootstrapNavbarInfo` vs `ZdBootstrapPracticeDetails`) carry
   `account_segment` and are read by different code (#13 vs #14) — both must deliver MidMarket.
4. **`is_enterprise_practice` is effectively dead weight on the FE for rendering** here —
   toggling the bool alone does nothing for the allowlist/string-based sites.
