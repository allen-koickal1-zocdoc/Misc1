# 07 — Cross-Service Backend, Patient Impact, Experiments & Project Context

This document closes the gaps beyond the provider frontend + bootstrap: the broader **backend
service fleet** that consumes the segment, **patient-facing** impact, **experiment/flag
targeting**, and the **actual project context** for the MidMarket launch (which reframes the
whole analysis).

## ⭐ Project context (reframes everything)

The MidMarket launch is tracked as **`PTERODACTL-1857` / `PTERODACTL-1859`** ("Mid-Market Segment
Migration"). The Salesforce `account_segment__c` picklist goes from 3 → 4 values. **Target launch
≈ 2026-07-01.** Related Salesforce-side work: `SS-1155/1157/1158`.

> **Governing principle (from the project proposal / impact doc): "Mid-Market follows current
> Enterprise workflows, NOT Local."**

This north star resolves most of the "decide" items in the other docs:
- Where code **defaults MidMarket to Local-like** (e.g. the FE allowlists that *exclude* it, or
  `=== 'Local'` checks that *include* it), that is likely **WRONG** vs. the intent and needs
  fixing so MidMarket behaves like Enterprise.
- Where code **defaults MidMarket to the enterprise/non-Local branch** (e.g. `== AccountSegment.Local`
  *exclusions*, or allowlists that now include MidMarket), that is likely **CORRECT**.

### Reconciliation: the local sandbox checkout is STALE
Docs 01–06 were written against the local sandbox checkout, where MidMarket is largely absent.
**Glean's index of the current default branches shows MidMarket is already added in several
places** (additive-only enum changes, done well ahead of launch):
- `api-specs` provider-grouping `OrganizationType` enum → **MidMarket added 2026-04-28**, client published `v17.1.32620`.
- monolith `ZocDoc.Constants/Provider/AccountSegment.cs` and `ZocBill.CommonModel/AccountSegment.cs` → `MidMarket = 4` (~2026-04-29).
- `provider-profile` `ProviderProfile.Shared.Enums.AccountSegment` → `MidMarket = 4`.
- **FE `shared/core/src/utils/accountSegmentUtils.ts` `isEnterprisePractice()` already includes
  `MidMarket`** on the indexed branch (the local checkout does NOT — it shows only HealthSystem/LPG).

**Action:** before acting on docs 01–06, diff against current `main` — some "MidMarket excluded
by default" findings are already remediated. The *patterns* and *landmine locations* remain
accurate; the *as-of-checkout state* may not.

## Patient-facing impact (mostly none)

A provider's account segment barely affects what **patients** see. Verified via Glean across
marketplace search (`yass`), sponsored ads (`spo-service`), patient web app, booking.

| Patient surface | Segment-dependent? | Notes |
|-----------------|--------------------|-------|
| **Search ranking / relevance** (`yass`) | **No** | Ranking features are provider qualities, badges, availability, distance, insurance — zero segment/strategic refs in scoring code. |
| **Provider profile page** | **No** | Patient profile + doctor-card components have zero segment refs. All `AccountSegment`/`IsEnterprise`/`IsStrategic` consumers are provider-facing or CSR. |
| **Booking flow — post-booking insurance eligibility** | **Yes (1 gate)** | `ZocDoc.Booking.../BookingInsuranceEligibilityInitiationService.IsAccountSegmentEligibleForInsuranceEligibilityFeatures` → Local + LPG + **MidMarket** eligible; **HealthSystem excluded**. MidMarket already coded as eligible. ✅ |
| **Health-system patient directory** ("Top hospitals in {city}") | **No (uses `strategicId`)** | "Featured vs more hospitals" is driven by `strategicId` + curated partnership, **not** `OrganizationType.HealthSystem`. Setting a practice to MidMarket does NOT change its directory presence. Document this decoupling. |
| **Sponsored results placement** | **No** | Auction bids on conversion × cost-per-booking; no segment input. `AdsConstants` has `maxLocalDailyCap` vs `maxStrategicDailyCap` (budget cap by *campaign strategic status*, not OrganizationType) — a billing/ops knob, not patient ranking. |

**Net:** the only material patient-visible segment branch is the insurance-eligibility check, and
MidMarket is already handled there. The health-system directory decoupling (strategicId, not
segment) is the key thing to call out so MidMarket isn't assumed to flow into those pages.

## Backend service fleet — consumers, landmines, and client bumps

The known breaking-change pattern: **a new `OrganizationType` enum value can make downstream
deserializers throw.** Every service consuming `Zocdoc.ProviderGrouping.Client` must take the
bumped client (**≥ `17.1.32620`**) *before* provider-grouping emits `MidMarket`.

### Throw landmines (highest risk)
| # | Service / file | Risk | Status |
|---|----------------|------|--------|
| 1 | **provider-profile** `ProviderProfile.Externals/Pogs/PogsCaller.cs` → `GetAccountSegment()` | exhaustive switch threw `InvalidOperationException` on unknown value → all batch profile ops for MidMarket accounts fail | **Fixed** (PR #2157: added `MidMarket` case + client bump). Verify shipped to prod. |
| 2 | **monolith** `ProviderAccountSegment/ProviderAccountSegmentService.cs` → `GetAccountSegment(OrganizationMembershipV3)` | switch `default: throw` → bootstrap fails | **Fixed** (PR #64990). |
| 3 | **ZocBill** `ZocBill.AccountingService/.../BillingAccountingObjectGraphConverter.cs` → `GetAccountSegmentToUse` | casts `(AccountSegment) AccountSegmentId`; downstream `providerBillItemMetaData[(accountSegment, billItem.Type)]` dict lookup will throw **`KeyNotFoundException`** at invoicing if MidMarket=4 metadata rows are missing | **OPEN — biggest billing risk.** Either add MidMarket rows to `ProviderBillItemType`/`ProviderAccountSegment` metadata, or remap MidMarket→Enterprise like HealthSystems is special-cased today. |

### Client-consumer services that branch on `OrganizationType` (bump client + decide MidMarket bucket)
Per the "MM follows Enterprise" principle, the right call for most is **treat MidMarket like the
non-Local / enterprise branch** — but each needs explicit confirmation:

| Service | File / logic | MidMarket default | Decision |
|---------|--------------|-------------------|----------|
| **legal-agreement** | `PracticeUserAgreementImpl.cs` — `== HealthSystem` auto-signs a synthetic UA | MidMarket → **not** auto-signed (Local-like) | If MM = Enterprise, likely should auto-sign → broaden check |
| **book-online-button-service** | `PracticeToolsService.cs` — `== Local` uses `LocalEntityFlag`; else `NonLocalEntityFlag` + `ShouldStopChargingNewEnterprise` exp | MidMarket → **non-Local charging path** (enterprise) | Confirm MM belongs in new-enterprise charging cohort |
| **provider-quality** | `PatientChoiceImpl.cs` — `isLocalPractice = (type == Local)` | MidMarket → non-Local path | Confirm Patient-Choice eligibility |
| **operations-provider-onboarding** | `InstantActivationEligibilityCheckService.cs` — HealthSystem can activate without signed UA | MidMarket → must have signed UA (non-HS) | Ties to legal-agreement #; confirm |
| **spo-service** (Scala) | `ProviderGroupingCallerWrapper.scala` — `isLPG = (== LargeProviderGroup)` | MidMarket → not LPG | Confirm any LPG-only SPO logic |
| **appointment-accounting-api** (Scala) | `CancellationCapService.scala` — keeps only Local + LPG; *"Filters out Health Systems"* | MidMarket → **silently EXCLUDED** from cancellation-cap calc | **Landmine-by-omission**: if MM should have caps (enterprise-like), add MidMarket to kept buckets |
| **api2-gql** | `PracticeActionsService.cs` — `IsLocalPracticeAsync` switch `{Local→true, null→true, _→false}` | MidMarket → false (non-Local) | Safe default (no throw); confirm consumers |

**Pass-through consumers (no branch, but still need client bump to deserialize MidMarket safely):**
operations-provider-onboarding `ProviderGroupingServiceCaller`/`PracticeProfileService`,
provider-insurance-platform, budget-management, spo-provider, non-phi-gql (`FakeProviderGroupingService`).

### Intake (branches on monolith `AccountSegment`)
- **monolith** `Provider/.../Intake/ProviderIntakeValidationService.cs` → `IsAllowedToEnableIntake`:
  excludes only `HealthSystem` (behind FF `EnabledIntakeForHealthSystems`). MidMarket → not
  HealthSystem → **intake allowed by default** (Local-like). No throw. Confirm MM should be
  intake-eligible (per "MM = Enterprise" this may need review, since enterprise/HS intake is
  restricted).

### Domains with NO service-side segment dependence
- **Scheduling / scheduling-products / partner-syndication (Practice Solutions):** no backend
  runtime branching — segment usage is in dbt/Looker analytics only (handled by zd-dbt Phase-2,
  PR #3379).
- **Notifications / CRM / lifecycle comms:** no service-side branch — segment-based CRM lives in
  **Salesforce** workflows (SS-1155/1157/1158) and dbt/Looker (`account_segment_with_midmarket`
  dimension).

## Experiment / feature-flag targeting by segment

Two classes, behaving oppositely for MidMarket:

### Already MidMarket-aware (no action) ✅
- **FE `isEnterprisePractice()` allowlist** (indexed branch) now includes MidMarket → everything
  delegating to it: `provgro_should_show_home_enterprise_p0` (MidMarket gets enterprise home view),
  `provgro_new_onboarding_experience` (correctly *excludes* MidMarket — new experience is
  Local-only), manual-calendar/prominent-availability banner (excludes MidMarket).
- **monolith `GetIsEnterprisePractice`** (`ShouldBootstrapIsEnterprise`) — `LPG || MidMarket`
  (still excludes HealthSystem — the documented divergence).
- **`ShouldShowRbacUserPageToAllEnterprise`** — `!= Local` ⇒ MidMarket included. ✅
- **Insurance eligibility** — MidMarket included. ✅

### Needs review — hardcoded `== AccountSegment.Local` gates that silently EXCLUDE MidMarket ⚠️
- **`Synchronizer.OnlyAllowLocalPracticesToViewIntegrationPage`** — Integration settings page,
  `== Local` when on → MidMarket loses it. (Per "MM = Enterprise" this exclusion may be intended.)
- **`Provider.ShouldShowIntakeUpsellWithAppointmentCard`** — `== Local` → MidMarket never sees the
  intake upsell. ⚠️ Likely an oversight if MM should be treated like Local for sales/upsell.
- **`Provider.EnableNewCancellationReasonFlowForAllLocal`** — `== Local`; but a sibling
  `...ForAllPractices` flag can still cover MidMarket.
- **`Auth.HideUsersPageForSSOEnabledPractices`** — references `AccountSegment.Local`; review branch.

### Not segment-keyed (no change)
- **`PROVGRO_ENABLE_MIDMARKET`** (`provider-join/src/config/ab/experiments.ts`) — gates the
  self-signup "11+ provider offramp"; keyed by **tracking ID + form practice-size**, default OFF.
  Owned by Provider Growth (PROVGRO). Not an account-segment audience.
- **enterprise-tools backend** (`/tools/v2/enterprise/*` → **thirdparty-configuration** service) —
  authorization is **CSR-role JWT policies** (`csr_can_edit_white_label_configs`,
  `logged_in_csr_user`, etc.), **not** segment-gated. Resolves the open FE question: there is
  intentionally no segment guard because gating is by internal staff role. No MidMarket change.

### Could not confirm from code
Live rollout %/on-off state of `ShouldBootstrapIsEnterprise` and `provgro_enable_midmarket` live
in the AB runtime DB, not indexed code. Use the AB admin tool / `ab-lookup` for exact state.

## Additions to the launch checklist (doc 05)

These supplement doc 05 §A–G:
1. **Bump `Zocdoc.ProviderGrouping.Client` (≥17.1.32620) in every consumer before producer emits
   MidMarket:** provider-profile, monolith, api2-gql, legal-agreement, book-online-button-service,
   provider-quality, operations-provider-onboarding, spo-service, appointment-accounting-api
   (+ pass-through consumers). Coordinate sequencing.
2. **ZocBill metadata** — add MidMarket=4 rows to `ProviderBillItemType` / `ProviderAccountSegment`
   (or remap to Enterprise) to avoid `KeyNotFoundException` at invoicing. (Highest billing risk.)
3. **appointment-accounting-api cancellation caps** — add MidMarket to the kept buckets if it
   should have caps (enterprise-like).
4. **Confirm "MM = Enterprise" per-service:** legal-agreement UA auto-sign, instant-activation UA
   policy, syndication charging cohort, Patient Choice eligibility, intake eligibility, intake
   upsell, Integration page.
5. **Verify the already-merged throw-landmine fixes shipped to prod** (provider-profile PR #2157,
   monolith PR #64990) before launch.
6. **Document the patient-directory decoupling** — MidMarket does not flow into patient
   health-system directory pages (those use `strategicId`/curation).
