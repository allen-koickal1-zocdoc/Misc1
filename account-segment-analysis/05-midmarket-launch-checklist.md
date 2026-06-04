# 05 — MidMarket Launch Checklist

A consolidated, ordered checklist of everything that must change to introduce the `MidMarket`
segment safely, plus the highest-risk gotchas. Cross-references the detailed docs.

> **Sequencing principle:** consumers/clients must accept the new value **before** producers
> emit it. The in-code comments in provider-grouping warn that adding an enum value is an
> API-breaking change.

## Status snapshot (what's already done vs. not)

| Layer | MidMarket present? |
|-------|--------------------|
| monolith `zocdoc_web` (AccountSegment enum, ProviderAccountSegmentService switch, bootstrap `is_enterprise_practice`) | ✅ already on default branch (per Glean) — **verify it shipped** |
| `provider-profile` AccountSegment enum | ✅ already on default branch |
| `ZocBill.CommonModel.AccountSegment` (SQL-backed) | ✅ value exists — **but SQL rows must be backfilled** |
| `provider-grouping` (local repo, `main`) | ❌ not present — **needs the change** |
| `provider-join-service` / `practice-user-permissions` / `practice-authorization-proxy` | ❌ no segment logic / client bump only |
| frontends (`provider-fe-monorepo`, `frontend-monorepo`) | ❌ default to "Local-like" everywhere |

## A. provider-grouping (the authority) — REQUIRED

1. `src/ProviderGrouping/Model/Enums/OrganizationType.cs` — **append** `MidMarket,` (append
   only; never reorder/remove — DB stores names).
2. `src/ProviderGrouping.Web/service.yaml:1225-1230` — add `- MidMarket` to the
   `OrganizationType` enum; regenerate `Plinth/Models.generated.cs`.
3. `src/ProviderGrouping/Converters/Converters.cs:10-18` — add
   `OrganizationType.MidMarket => OrganizationType.MidMarket,`.
4. `src/ProviderGrouping.Web/Extensions/DtoMappings.cs:26-31` — add
   `{ MidMarket, MidMarket }` to `OrganizationTypeEnumByWebType` (fixes both
   `MapEnumToWebType` and `MapWebTypeToEnum`).
5. `src/ProviderGrouping.Cron/Salesforce/SalesforceOrganizationService.cs`:
   - Add `const string MidMarketAccountSegment = "<exact SF picklist string>"` (**confirm the
     exact Salesforce segment text with RevOps** — e.g. "Mid Market").
   - Add `MidMarketAccountSegment => OrganizationType.MidMarket,` to `MapToOrganizationType`
     (L190-198).
   - **Widen the `WhereIn` filter (L59-60)** to include `MidMarketAccountSegment`, otherwise
     MidMarket accounts are never synced from Salesforce. *(Easy to forget.)*
6. **Publish/bump the `Zocdoc.ProviderGrouping.Client` NuGet** so consumers get the new value.
7. Decide MonolithSyncLambda behavior: today MidMarket is treated as non-HealthSystem → no
   monolith strategic hierarchy created (`Handler.cs:169,182`; `MetadataChangeProcessor.cs:244,294`;
   `MembershipChangeProcessor.cs:126`). No code change if "MidMarket ≠ strategic" is correct.
8. Update fakes/tests: `src/ProviderGrouping.Fake/FakeData.cs` and enum-set assertions.

## B. monolith `zocdoc_web` — VERIFY (already in index)

9. `ZocDoc.Constants/Provider/AccountSegment.cs` — `MidMarket = 4` ✅
10. `Provider/.../ProviderAccountSegment/ProviderAccountSegmentService.cs` —
    `case OrganizationType.MidMarket: return AccountSegment.MidMarket;` (prevents the
    `default: throw`) ✅
11. `Provider/.../SpaBootstrap/ProviderPageBootstrapService.cs` — `GetIsEnterprisePractice`
    includes `|| seg == AccountSegment.MidMarket` ✅ — **but audit every `isEnterprisePractice`
    definition; they are inconsistent** (one includes HealthSystem, one doesn't). Decide whether
    MidMarket counts as enterprise at each site.
12. `ZocBill.CommonModel.AccountSegment` — `MidMarket = 4` ✅. **SQL is the source of truth** —
    a process must write `ProviderAccountSegment` rows with `AccountSegmentId = 4` for MidMarket
    practices (backfill / Salesforce-driven sync), else `GetAccountSegmentFromSql` returns the
    old value and POGS is never consulted. *(Easy to forget.)*
13. Audit other `AccountSegment ==` branch sites for desired MidMarket behavior: OON opt-out
    modal (`== Local`), intake eligibility (`isAccountSegmentHealthSystem`), sync-feature page,
    referral promo.
14. Confirm AB flag `AbConfigs.Provider.ShouldBootstrapIsEnterprise` is on for the MidMarket
    rollout population (it gates `is_enterprise_practice`).

## C. provider-profile — VERIFY (already in index)

15. `src/ProviderProfile.Shared/Enums/AccountSegment.cs` — `MidMarket = 4` ✅. Verify any
    switch/`PogsCaller` there handles it.

## D. Consumers needing only a client bump

16. **practice-user-permissions** — bump `Zocdoc.ProviderGrouping.Client` after A.6; no logic
    change (never branches on `OrganizationType`). Verify the deserializer accepts the new value.
17. **practice-authorization-proxy** — no change.
18. **provider-join-service** — no change unless product adds a self-signup "MidMarket?" lead
    question (a new enum parallel to `SelfSignupHealthSystem`, plumbed to Salesforce). The real
    segment is still assigned later by Salesforce → provider-grouping.

## E. Frontend — `provider-fe-monorepo`

Decide per feature whether MidMarket should behave as Local or Enterprise, then:

19. `shared/core/src/types/bootstrapTypes.ts:69-73` — add `MidMarket: 'MidMarket'` to the
    `AccountSegment` const.
20. `shared/core/src/utils/accountSegmentUtils.ts` (`isEnterprisePractice`) — add `MidMarket`
    **if** MidMarket should be treated as enterprise (affects navbar badge #3, provider-home
    enterprise view #15-17, BoB onboarding #18).
21. Keep in sync the **inline negations**: `UniversalBanner.isLocalPractice` (banner #2),
    `settings/.../providersAndStaffPageV2/utils.isLocalPractice` (#9-10),
    `dashboard/.../dashboardUtils.isLocalPractice` (#12-13).
22. Review the **`=== 'Local'` exact-match sites** (highest risk — MidMarket currently takes the
    enterprise branch): SKU enrollment fetch (#6 `gqlHelper.ts:73-80`), Book-from-Google toggle
    (#7), Billing empty-enrollment error (#8). If MidMarket should behave like Local for
    billing/SKUs, change `=== 'Local'` to include MidMarket.
23. Review the `=== 'HealthSystem'` Dispute control (#14) — MidMarket shows Dispute by default.
24. **BoB auto-enrollment write side-effect (#18)** — confirm whether MidMarket practices should
    be auto-enrolled into the Book-on-Behalf booking-link flow (it writes an entity flag).
25. `apps/spo-webapp/src/types/window.d.ts:77` — add `'MidMarket'` to the
    `PracticeAccountSegment` literal union.
26. Ensure both bootstrap objects (`ZdBootstrapNavbarInfo`, `ZdBootstrapPracticeDetails`)
    deliver `account_segment: 'MidMarket'` consistently.

## F. Frontend — `frontend-monorepo`

27. `packages/utils-browser/src/useShouldShowHomeNewBadge.ts:4` — decide whether to add
    `'MidMarket'` to `ENTERPRISE_SEGMENTS` (Home "New" badge; affects inbox + calendar).
28. **Replace the hardcoded `midMarketPracticeIds.json` carve-out (#8)** in
    `provider-dashboard-web-app/.../SyncedCalendarNoAvailability/` with a real
    `account_segment === 'MidMarket'` check, then delete `midMarketPracticeIds.ts/.json`.
    **(Top cleanup target.)**
29. Review `=== 'HealthSystem'` sites: Manage Spend button (#4), Spend/Bookings Breakdown
    banners (#5/#6) — MidMarket sits on the non-HealthSystem side.
30. Verify boolean-driven branches behave correctly given the BE values: Search Status/Score
    (#7), spend banner gating (#9), appointment dispute (#10).
31. `webapps/scheduling-web-app/src/types/ZdBootstrapTypes.ts:7` — add `'MidMarket'` to the
    `PracticeAccountSegment` union (the only typed union in this repo). Consider sharing one enum
    across webapps to close the coverage gap (others use loose `string?`).

## G. Navbar, page & feature-level decisions (monolith) — see [`06-navbar-and-page-visibility.md`](06-navbar-and-page-visibility.md)

Navbar/page *navigation* is overwhelmingly role/feature-flag driven, so there is little to
change there — but the following segment-enum gates and feature gates each need an explicit
MidMarket decision:

32. **Integrations settings page** (`ProviderHeaderIconDisplayService.IsAllowedPracticeSegmentForIntegrationsPage`)
    — when FF `Synchronizer.OnlyAllowLocalPracticesToViewIntegrationPage` is ON, only
    `AccountSegment.Local` sees the page. **Decide:** should MidMarket see Integrations? If yes,
    this `== Local` check must be widened (it currently excludes MidMarket). The flag is
    DefaultOff today, so no impact until/unless it's turned on.
33. **SPO / Sponsored Results** is gated by `IsStrategicPractice()` (non-null `strategicId`) in
    `GetHeaderIconsConfig`, **NOT** by AccountSegment. **Decide:** will MidMarket practices be
    "strategic"? If they get a `strategicId` (like HealthSystem via the Strategic sync) they
    will NOT see SPO; if not, they will. No segment code change needed — but confirm the
    expected strategic status of MidMarket orgs so the SPO outcome is intentional.
34. **Insurance-eligibility on appointment card**
    (`BookingInsuranceEligibilityInitiationService.IsAccountSegmentEligibleForInsuranceEligibilityFeatures`)
    — currently Local + LargeProviderGroup only (HealthSystem excluded; comment predates
    MidMarket). **Decide & add MidMarket explicitly** — it likely defaults to *ineligible* today.
35. **Intake enablement** (`IsAllowedToEnableIntake`) — excludes HealthSystem unless FF
    `EnabledIntakeForHealthSystems`. MidMarket defaults to allowed (not HealthSystem). Confirm.
36. **Intake upsell** (`ShouldShowIntakeUpsellWithAppointmentCard`, `GetAbatementFlagValueV2`)
    and **new cancellation flow** (`EnableNewCancellationReasonFlowForAllLocal`) — both
    `AccountSegment.Local` only. MidMarket excluded by default. **Decide** whether MidMarket
    should be treated like Local for these.
37. **"Skip new-provider onboarding redirect"** (`ProviderFlowControlService`) — currently
    `== LargeProviderGroup` only. MidMarket would still go through the new-provider onboarding
    flow. Confirm that's intended.
38. **`enterprise-tools` app** (`/tools/v2/enterprise/*`, White-Label + Developer-API) is
    backend-route-enforced, not FE-segment-gated. Confirm with the backend owners whether
    MidMarket should have access to White-Label / Branded Directory tooling.
39. **Audit every `AccountSegment ==` / `is_enterprise_practice` site in the monolith for the
    MidMarket bucket** — these use equality checks (no throw), so MidMarket silently falls into
    the "else" branch of each unless explicitly handled (OON opt-out modal `== Local`,
    sync-feature page, referral promo, the two divergent `isEnterprisePractice` definitions).

> Note on signup: MidMarket is already live in the **provider-join** self-signup flow behind
> A/B experiment `PROVGRO_ENABLE_MIDMARKET` (practice-size dropdown) — unrelated to segment
> page-gating, but confirms the initiative is active and an experiment key already exists.

## The "easy to forget" landmines (read this twice)

1. **Salesforce `WhereIn` filter** (A.5) — MidMarket accounts won't even be pulled from
   Salesforce unless the filter is widened.
2. **The SQL backfill** (B.12) — the monolith trusts SQL over POGS; without
   `AccountSegmentId = 4` rows, MidMarket practices keep their old segment regardless of POGS.
3. **Exact `=== 'Local'` FE sites** (E.22) — MidMarket silently goes to the *enterprise* branch
   (skips SKU fetch, auto-activates Google toggle, suppresses billing error).
4. **The 4 hand-maintained "is enterprise/local?" helpers** (E.20-21, F.27) — they don't share a
   definition and all currently bucket MidMarket as Local.
5. **`is_enterprise_practice` excludes HealthSystem but includes MidMarket** (monolith), while the
   FE allowlist is the opposite — any feature mixing the string and the bool will be inconsistent
   for MidMarket.
6. **BoB auto-enrollment write side-effect** (E.24) — a behavioral, persisted change, not just UI.
7. **SPO depends on strategic status, not segment** (G.33) — MidMarket's SPO visibility is
   decided by whether its orgs get a `strategicId`, not by any segment code. Confirm the
   intended strategic status so SPO doesn't silently disappear (or appear) for MidMarket.
8. **Feature gates default MidMarket the "wrong" way** (G.34-36) — insurance eligibility likely
   defaults MidMarket to *ineligible* (pre-MidMarket comment), while Local-only features (intake
   upsell, new cancellation flow) *exclude* it. Each needs an explicit decision; none will
   "just work."

## Suggested rollout order

```
provider-grouping enum + service.yaml (A.1-A.4)
   → publish client (A.6)
   → verify monolith switch + AccountSegment enums shipped (B.9-B.11, C.15)
   → backfill SQL rows + widen Salesforce filter + add SF string mapping (A.5, B.12)
   → bump client in practice-user-permissions (D.16)
   → enable AB flag for rollout population (B.14)
   → frontend: add enum/union values, decide enterprise vs local per feature,
     replace midMarketPracticeIds.json (E + F)
```
