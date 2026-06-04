# Account Segment — Page Rendering & Behavior Analysis

> Deep analysis of every page/component/service that **renders or behaves differently
> based on a practice's account segment**, across Zocdoc's provider frontend and backend.
> Written to support the launch of the new **MidMarket** segment.

## What is an "account segment"?

Every practice is classified into an **account segment** — the canonical enum has three
values today:

| Segment | Meaning | "Enterprise"? |
|---------|---------|---------------|
| `Local` | Independent / SMB practice (the default) | No |
| `LargeProviderGroup` | Large multi-provider group (formerly "Enterprise", renamed 2021-10-04) | Yes |
| `HealthSystem` | Hospital / health system | Yes (mostly — see nuances) |

A **fourth segment, `MidMarket`, is being launched** — tracked as **`PTERODACTL-1857/1859`
("Mid-Market Segment Migration")**, target launch **≈ 2026-07-01**. This documentation maps the
full surface area that must be understood/updated, and — critically — documents what each code
path does **by default** when an unrecognized new segment appears.

> **Governing principle for the launch: "Mid-Market follows current ENTERPRISE workflows, NOT
> Local."** Wherever code defaults MidMarket to Local-like behavior, that's likely wrong vs. the
> intent and needs fixing; wherever it defaults MidMarket to the enterprise branch, that's likely
> correct. See [`07-cross-service-patient-and-experiments.md`](07-cross-service-patient-and-experiments.md).

> ⚠️ **Two caveats on freshness:** (1) Docs 01–06 were written against the **local sandbox
> checkout**, which is **stale** — MidMarket is already added on several default branches (the FE
> `isEnterprisePractice` allowlist, the monolith, provider-profile, the provider-grouping enum +
> published client). Some "MidMarket excluded by default" findings are already remediated on
> `main`. The *patterns and landmine locations* hold; the *as-of-checkout state* may not. Diff
> against current `main` before acting. (2) file:line references were accurate at writing.

## The one-paragraph mental model

The segment is owned by the **provider-grouping** service as an `OrganizationType` enum
(persisted in DynamoDB). It is sourced from Salesforce (for Local/LargeProviderGroup) or
the Strategic sync (for HealthSystem). The **monolith** reads it via provider-grouping's
Plinth API, maps it to its own `AccountSegment` enum (also persisted in a SQL table), and
emits two fields into the provider bootstrap: `account_segment` (string) and
`is_enterprise_practice` (bool). The **frontend** reads those two fields and gates
rendering. There is **no single switch** — dozens of independent call sites branch on
either the segment string or the boolean, and they are **not consistent** with each other.

```
 Salesforce (UltimateParentAccountSegment)          Provider Reference (strategics)
        │  "Local" / "Large Provider Group"                   │
        ▼                                                     ▼
 provider-grouping Cron                            provider-grouping StrategicUpdater
   MapToOrganizationType()                           hard-codes HealthSystem
        │                                                     │
        └──────────────►  OrganizationType enum  ◄────────────┘
                          (DynamoDB, source of truth)
                                    │  Plinth Web API (service.yaml enum)
                                    ▼
                       monolith: ProviderAccountSegmentService
                         OrganizationType → AccountSegment
                         (also reads/writes a SQL table = SQL is source of truth)
                                    │
                                    ▼
                       monolith: ProviderPageBootstrapService
                         emits  account_segment : string
                                is_enterprise_practice : bool
                                    │
                                    ▼  provider bootstrap (window.ZdBootstrap*)
        ┌───────────────────────────┴───────────────────────────┐
        ▼                                                         ▼
 provider-fe-monorepo                                      frontend-monorepo
 (settings, dashboard, provider-home,                     (provider-dashboard-web-app,
  spo, phi-safe, synchronizer, shared/core)                provider-inbox, provider-calendar, …)
```

## Documents in this folder

| File | Covers |
|------|--------|
| [`01-segment-data-flow.md`](01-segment-data-flow.md) | End-to-end data flow + the three competing "is enterprise?" definitions and where the boolean vs string signals diverge |
| [`02-backend-lifecycle.md`](02-backend-lifecycle.md) | `provider-grouping` (the authority), Salesforce/Strategic sync, the Plinth web enum, the monolith mapping, and every `switch`/`throw` landmine |
| [`03-frontend-provider-fe-monorepo.md`](03-frontend-provider-fe-monorepo.md) | Every rendering branch in `provider-fe-monorepo` (shared/core, settings, dashboard, provider-home, spo, phi-safe, synchronizer) |
| [`04-frontend-frontend-monorepo.md`](04-frontend-frontend-monorepo.md) | Every rendering branch in `frontend-monorepo` (provider-dashboard-web-app, inbox, calendar, scheduling, etc.) + the patient "Health Systems" disambiguation |
| [`06-navbar-and-page-visibility.md`](06-navbar-and-page-visibility.md) | **Navigation & whole-page visibility per segment** — which navbar items/pages each segment sees (Integrations page, SPO, enterprise-tools), and the concrete feature-level "X for segment Y" rules |
| [`07-cross-service-patient-and-experiments.md`](07-cross-service-patient-and-experiments.md) | **Beyond the provider FE** — project context (PTERODACTL/"MM=Enterprise"), patient-facing impact, the backend service fleet (throw landmines, client-bump consumers, ZocBill), and experiment/flag targeting |
| [`05-midmarket-launch-checklist.md`](05-midmarket-launch-checklist.md) | Consolidated, ordered change checklist across every layer + the highest-risk gotchas |

## The five things to remember (TL;DR)

1. **Default behavior for a new segment is "Local-like" almost everywhere on the FE.**
   The allowlists (`isEnterprisePractice`) and denylists (`isLocalPractice`) both bucket an
   unknown segment as Local. With zero code changes, MidMarket practices get the Local
   homepage, Local banners, Local header — and **get auto-enrolled into the Book-on-Behalf
   booking-link flow** (a write side-effect — review this).

2. **Three independent, hand-maintained "is enterprise?" definitions exist** and must be
   kept in sync (one allowlist + two inline `isLocalPractice` negations in
   provider-fe-monorepo, plus an `ENTERPRISE_SEGMENTS` array in frontend-monorepo).

3. **Two parallel signals** — the `account_segment` **string** and the
   `is_enterprise_practice` / `is_strategic_practice` / `is_health_system` **booleans** — are
   not derived from each other on the FE. Updating one does not propagate to the others.

4. **The monolith's `is_enterprise_practice` = `LargeProviderGroup || MidMarket`** (gated by
   an AB flag) — and notably **excludes HealthSystem** — which contradicts the FE allowlist
   (`HealthSystem || LargeProviderGroup`). MidMarket is already wired into the monolith on
   default branches, but **not** in the local `provider-grouping` repo or the frontends.

5. **The biggest cleanup target:** `provider-dashboard-web-app` already carries a stale,
   hardcoded `midMarketPracticeIds.json` (1,671 practice IDs from a Snowflake snapshot) used
   to subtract mid-market practices from the enterprise branch of one modal. Once
   `account_segment === 'MidMarket'` ships in the bootstrap, this should be replaced with a
   segment check and the JSON deleted.

---
*Generated from a deep multi-repo code analysis of the sandbox checkout. File:line references
were accurate at time of writing; verify against current `main` before making changes.*
