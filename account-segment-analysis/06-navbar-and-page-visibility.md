# 06 — Navbar & Whole-Page Visibility by Segment

This document answers the concrete question: **"Which navbar items and whole pages does each
segment actually see?"** (e.g. "Is the Integrations page Local-only?" "Is SPO hidden for
HealthSystem?"). It goes a level deeper than the in-page rendering in docs 03/04 — here we
cover *navigation* and *page access*.

## The headline (read this first)

> **Navbar/page visibility is almost entirely NOT decided by account segment.** It is decided
> by **user roles + feature flags + per-practice entity flags**, computed in the monolith.
> Segment is mostly used for *in-page* rendering (docs 03/04) and a handful of *feature*
> gates — not for which navbar icons or pages appear.

There is exactly **one** navbar/page item gated directly on the segment enum (the
**Integrations settings page**, Local-only behind a flag). The commonly-assumed rules turn
out to be driven by *adjacent* signals:

| Common assumption | Reality |
|-------------------|---------|
| "Integrations page is Local-only" | ✅ **True**, but only when FF `OnlyAllowLocalPracticesToViewIntegrationPage` is ON (currently DefaultOff). Then `AccountSegment == Local` is required. |
| "SPO/Sponsored is hidden for HealthSystem" | ⚠️ **Not a segment rule.** SPO is hidden when `IsStrategicPractice()` (the practice has a non-null `strategicId`). Strategic status *correlates* with managed/enterprise accounts but is a separate flag from the segment enum. |
| "Enterprise-tools is enterprise-only" | ⚠️ Implied by the `/tools/v2/enterprise/*` route + name, but the gating is **backend-enforced** (route + bundle serving); the FE bundle has no segment guard. |

## How navbar visibility is actually computed

### Backend builds the item set
`zocdoc_web` — `Provider/ZocDoc.Provider.Impl/Services/ProviderHeaderIconDisplayService.cs`,
method `GetNavBarItemsToShow(provider)`:
```csharp
if (IsVisibleToCsr() || userRoles.Contains(UserRoleType.FullAdmin)) {
    if (showProviderhomeIcon) navbarItemsToReturn.Add(NavBarItem.HomeIcon);  // FF + entity flags
    navbarItemsToReturn.Add(NavBarItem.Calendar);
    navbarItemsToReturn.Add(NavBarItem.Inbox);
    navbarItemsToReturn.Add(NavBarItem.Performance);
    navbarItemsToReturn.Add(NavBarItem.Providers);
    if (GetHeaderIconsConfig(provider).ShowSponsoredResultsIcon) navbarItemsToReturn.Add(NavBarItem.Spo);
    if (_providerVideoVisitValidationService.DoesPracticeHaveZvs(provider)) navbarItemsToReturn.Add(NavBarItem.VideoVisit);
} else { /* per-role subsets */ }
```
**No `AccountSegment` / `is_enterprise_practice` branching anywhere in this method.** The result
is emitted as `navbar_items_to_display` in the bootstrap.

### Frontend renders the intersection
`shared/core/src/components/TopNavbar/navbar/utils.ts:32-44`: if the backend supplied a
non-empty `navbarItemsToDisplay` set and the user isn't spoofing, the FE shows **only** items
whose `key` is in that backend set (the per-item `isVisible` boolean is bypassed). If the set
is empty (or spoofing), it falls back to the per-item `isVisible` booleans. So **the backend
set is authoritative**; the bootstrap booleans below are the FE fallback.

## Navbar item catalog (header) — gating signal & segment dependence

Source: `shared/core/src/components/TopNavbar/navbar/constants.ts`.

| Item (key) | FE-fallback signal | Role gate | Route | Segment-gated? |
|------------|--------------------|-----------|-------|----------------|
| Home (`home`) | `showPracticeHomeIcon` (`should_use_homepage`) | FullAdmin | `/provider/{cloudId}/home` | No (FF/entity flag). Home **"New" badge** IS segment-gated (below) |
| Calendar (`calendar`) | always | FullAdmin OR AppointmentManagement | `/provider/.../calendar` | No |
| Inbox (`inbox`) | `showInbox` (`should_show_inbox`) | FullAdmin OR ApptMgmt | `/provider/inbox/{cloudId}` | No |
| Performance (`report`) | always | FullAdmin OR Billing OR SettingsMgmt | `/provider/dash/performance` | No |
| Providers (`providers`) | always | FullAdmin OR SettingsMgmt | `/provider/config/settings/practice/providers-and-staff` | No |
| **Sponsored / SPO** (`spo`) | `showSpoIcon` (`show_sponsored_results_icon`) | FullAdmin OR Marketing | `/provider/sponsoredresults/about` | **No — gated by `IsStrategicPractice`** |
| Video visit (`videoVisit`) | `showVideoVisitIcon` (`show_video_visits_for_all_patients`) | FullAdmin | `/provider/videovisit/waitingroom/hub` | No (ZVS) |
| Dashboard (`report-option-1`) | `hasPerformanceDashboardEnabled` | — | `/practice/{cloudId}/dashboard` or `/provider/dash/performance` | No (FF) |
| Breakdown (`report-option-2`) | `isPerformanceBreakdownEnabled` | — | `/practice/{cloudId}/performance-breakdown` | No (FF/entity flag) |
| Patient Choice (`report-option-3`) | `isPatientChoiceEnabledForPractice` | — | `/practice/{cloudId}/patient-choice` | No (FF/entity flag) |
| Appointment Report (`report-option-4`) | `is_new_appointment_report_enabled` | — | appointment report | No (FF) |

Dropdown items (`addProviders`, `manageReferrals`, `settings`, `features`, `invitePractices`,
`helpCenter`, `contactUs`, `changeUserView`, `signout`) are gated by roles + feature flags +
add-on/referral eligibility — **none by segment**. `settings_landing_page_href` is role-based,
not segment-based.

> Note: `navbarInfoUtils.ts` also hides the SPO link from a **hardcoded practice blocklist**
> (`practicesToHideSpoLinkFrom = ['pt_I_Pwh7CPaU2MDqoanJVasx']` — Women's Care Tampa/Orlando).
> Not segment-related, but worth knowing it exists.

## The SPO nuance (important)

`ProviderHeaderIconDisplayService.GetHeaderIconsConfig`:
```csharp
bool providerIsNotStrategic = !provider.IsStrategicPractice();   // IsStrategicPractice() => GetStrategicId() != null
return new HeaderIcons { ShowSponsoredResultsIcon = providerIsNotStrategic };
```
SPO is hidden for **strategic** practices (non-null `strategicId`), shown otherwise —
**regardless of AccountSegment**. Local/LPG/HealthSystem/MidMarket all get SPO iff they are not
strategic. Because HealthSystem orgs are created via the Strategic sync (they always get a
`strategicId` — see [`02-backend-lifecycle.md`](02-backend-lifecycle.md) §1 Path B), HealthSystem
practices effectively never see SPO — but the *mechanism* is strategic status, not the segment.

## The one segment-gated page: Integrations / Calendar-Sync

`ProviderHeaderIconDisplayService`:
```csharp
private bool IsAllowedPracticeSegmentForIntegrationsPage(ICachePractice provider) {
    if (_featureFlagChecker.IsOn(AbConfigs.Synchronizer.OnlyAllowLocalPracticesToViewIntegrationPage))
        return _providerAccountSegmentService.GetAccountSegment((ProviderId)provider.Id) == AccountSegment.Local;
    return true;
}
```
Used to gate `SettingsNavbarItem.Integrations` (alongside FF
`ShouldShowPracticeLocationIntegrationPage` and `IsAnyLocationSynced`).
`OnlyAllowLocalPracticesToViewIntegrationPage` is **`[DefaultOff]`**.

| Flag state | Local | LargeProviderGroup | HealthSystem | MidMarket |
|------------|-------|--------------------|--------------|-----------|
| OFF (default) | ✓ | ✓ | ✓ | ✓ |
| ON | ✓ | ✗ | ✗ | ✗ (`!= Local`) |

> The separate `SettingsNavbarItem.Synchronizer` ("Sync settings") item is gated only by
> `IsProviderIntegrated(...)` — no segment gating.

## Frontend apps whose existence implies a segment

- **`apps/enterprise-tools`** (provider-fe-monorepo): served under `/tools/v2/enterprise/*`.
  Despite the name, it hosts the **White-Label / Branded-Directory** tool
  (`/tools/v2/enterprise/white-label/*`) and the **External Developer API** sample app &
  credential manager (`/tools/v2/enterprise/external-api-*`). The FE bundle reads **no segment
  signal at all** (grep for segment terms in `apps/enterprise-tools/src` → zero matches); access
  is **backend-enforced** via route/bundle serving. So it is an "enterprise" surface by routing
  convention, not by a FE segment guard.
- **`apps/spo-webapp`** (Sponsored Results): no segment gating in its router; redirects are
  enrollment/route-state based. Only the *navbar icon* is gated (strategic-practice, above).
- **`apps/synchronizer-webapp`** (calendar/EHR sync) and `webapps/scheduling-web-app`: no
  segment guard in routing — flat route switches, no redirect/null on segment.
- **No Local-only or HealthSystem-only whole webapp/page exists in the FE.** No app reads
  `account_segment` to decide whether to render its entire page tree.

## No FE whole-page redirect is keyed on segment

A broad search (`<Redirect`, `history.replace`, `return null`, `404` co-located with segment
terms) found **no** whole-page redirect/404/null-return gated on `account_segment`. Segment in
the FE only drives:
1. **Home button "New" badge** (`NavbarMezzified.tsx:74-111`; `useShouldShowHomeNewBadge.ts`) —
   a badge, not item visibility.
2. **UniversalBanner alert filtering** (`UniversalBanner.tsx:27-71`) — in-banner content.
3. **In-page elements** in provider-dashboard-web-app (dispute actions, dashboard header,
   SearchStatusScore) — see [`04-frontend-frontend-monorepo.md`](04-frontend-frontend-monorepo.md).

## Segment-gated FEATURES (not navbar items, but the concrete "X for segment Y" rules)

These are the real per-segment behavior differences at the feature level, mostly excluding
HealthSystem or restricting to Local:

| Feature | Rule | Local | LPG | HealthSystem | MidMarket (default) |
|---------|------|-------|-----|--------------|---------------------|
| **Insurance-eligibility on appointment card** (`ShouldShowInsuranceEligibilityOnAppointmentCard`) | `IsAccountSegmentEligibleForInsuranceEligibilityFeatures` — "we don't allow health systems… practice must be local or LPG" | ✓ | ✓ | **✗** | likely ✗ (comment predates MidMarket) |
| **Intake enablement** (`IsAllowedToEnableIntake`) | excludes HealthSystem unless FF `EnabledIntakeForHealthSystems` | ✓ | ✓ | ✗ (unless FF) | likely ✓ |
| **Intake upsell w/ appointment card** (`ShouldShowIntakeUpsellWithAppointmentCard`) | `AccountSegment.Local` only | ✓ | ✗ | ✗ | ✗ |
| **New cancellation reason flow** (`EnableNewCancellationReasonFlowForAllLocal`) | `AccountSegment.Local` only | ✓ | ✗ | ✗ | ✗ |
| **Skip "new provider" onboarding redirect** (`ProviderFlowControlService`) | `== LargeProviderGroup` | ✗ | ✓ | ✗ | ✗ |
| **`is_enterprise_practice` bootstrap field** | FF `ShouldBootstrapIsEnterprise` && (`LargeProviderGroup` \|\| `MidMarket`) | false | true | **false** | **true** |
| **Home "New" badge** (`ShowHomeButtonNewBadge`) | `isEnterprisePractice = HealthSystem \|\| LargeProviderGroup \|\| MidMarket` | ✗ | ✓ | ✓ | ✓ |

> ⚠️ Note the contradiction repeated from doc 01: the backend `is_enterprise_practice` field
> **excludes HealthSystem** and **includes MidMarket**, while the monolith's *other*
> `isEnterprisePractice` definition (used for the Home badge) and the FE allowlist **include
> HealthSystem**. There is no single source of truth for "enterprise."

## MidMarket is already in the signup flow (new finding)

`frontend-monorepo/webapps/provider-join` self-signup has
`practiceSizeDropdownOptionsForMidmarket`, gated by A/B experiment **`PROVGRO_ENABLE_MIDMARKET`**
— a practice-size selector shown to mid-market signups. This is unrelated to account-segment
page gating (it's a lead-capture form), but it confirms MidMarket is an active, named initiative
with an experiment already wired up.

## Per-segment navbar/page visibility matrix (summary)

| Item / Page | Segment-gated? | Local | LPG | HealthSystem | MidMarket |
|-------------|----------------|-------|-----|--------------|-----------|
| Home / Calendar / Inbox / Performance / Providers | No | per role/flag | per role/flag | per role/flag | per role/flag |
| **SPO / Sponsored** | No (strategic flag) | ✓ if not strategic | ✓ if not strategic | usually ✗ (strategic) | ✓ if not strategic |
| Video Visit | No (ZVS) | if ZVS | if ZVS | if ZVS | if ZVS |
| Settings landing / dropdown | No (roles/FF) | same | same | same | same |
| **Integrations settings page** | **Yes (when FF on)** | ✓ | flag-ON: ✗ | flag-ON: ✗ | flag-ON: ✗ |
| Synchronizer "Sync settings" | No (`IsProviderIntegrated`) | if integrated | if integrated | if integrated | if integrated |
| enterprise-tools (`/tools/v2/enterprise/*`) | Backend-enforced (not FE) | — | — | — | — |

**Bottom line for the MidMarket launch:** there is very little segment-gated *navigation* to
update — the navbar is role/flag-driven. The places that genuinely branch on the segment enum
are: (1) the Integrations-page flag (`== Local`), (2) the feature gates in the table above
(insurance eligibility, intake, cancellation flow — mostly Local-only or HealthSystem-excluded),
and (3) the `is_enterprise_practice` computation. Decide MidMarket's bucket at each, remembering
MidMarket currently is enterprise for the bootstrap bool but Local-like for the `== Local` checks.
