# 02 — Backend Segment Lifecycle

How a practice gets its account segment on the backend, where the value is read/written,
how it reaches the bootstrap, and every place that **throws** when it sees an unrecognized
segment value.

> **Status note:** `MidMarket` has **already been added on the default branch** of the
> monolith (`zocdoc_web`) and `provider-profile` (confirmed via Glean code search). The
> local sandbox checkout of `provider-grouping` (on `main`) does **not** yet contain
> `MidMarket`, nor do `provider-join-service`, `practice-user-permissions`, or
> `practice-authorization-proxy`. So provider-grouping is the backend service still needing
> the change; the monolith snippets below are the authoritative reference for the mapping.

## 1. provider-grouping — the authority

### The enum (DynamoDB-backed source of truth)
`provider-grouping/src/ProviderGrouping/Model/Enums/OrganizationType.cs`
```csharp
// This Enum is used inside the Database, so do not remove values
public enum OrganizationType { Local, LargeProviderGroup, HealthSystem }
```
Persisted via:
- `Model/Dto/OrganizationDto.cs:29-30` — `[DynamoDBProperty(typeof(EnumConverter<OrganizationType>))]`
- `Model/Dto/OrganizationMemberDto.cs:22-23` — nullable variant on the member record

`EnumConverter` stores the **string name** (e.g. `"HealthSystem"`), so adding a new value is
forward-safe in DynamoDB. The danger is in code that reads the value through exhaustive
switches (see §2).

### Two distinct write paths

**Path A — Salesforce sync (Local & LargeProviderGroup ONLY).**
`provider-grouping/src/ProviderGrouping.Cron/Salesforce/SalesforceOrganizationService.cs`
- Constants: `LocalAccountSegment = "Local"` (L25), `LargeProviderGroupAccountSegment = "Large Provider Group"` (L26)
- The Salesforce query **filters to only those two segments**:
  ```csharp
  .WhereIn(x => x.UltimateParentAccountSegment,
      new[] { LocalAccountSegment, LargeProviderGroupAccountSegment });   // L59-60
  ```
  → **A MidMarket account would never even be pulled from Salesforce unless this filter is widened.**
- Mapping (landmine #1): `MapToOrganizationType` (L190-198)
  ```csharp
  return ultimateParentAccountSegment switch {
      LocalAccountSegment => OrganizationType.Local,
      LargeProviderGroupAccountSegment => OrganizationType.LargeProviderGroup,
      _ => throw new Exception($"Unexpected Account Segment [{ultimateParentAccountSegment}]")
  };
  ```

**Path B — Strategic sync (HealthSystem ONLY).** This is how HealthSystem orgs are created —
they are *not* created from a Salesforce segment string.
- `provider-grouping/src/ProviderGrouping/Service/StrategicUpdater.cs:171-186` —
  `CreateStrategicOrganization` **hard-codes** `organizationType: OrganizationType.HealthSystem`.
- Manual/API creation `OrganizationService.CreateOrganization` (`OrganizationService.cs:252-323`)
  accepts an `OrganizationType` and derives a `strategicId` only when it is HealthSystem
  (L305-307).

### Propagation within the domain
- `Model/Service/Organization.cs:14` holds the type; `DiffersFrom`/`HasChildOrganizationDiffs`/
  `HasMemberAttributeDiffs` (L120/139/152) compare it → a segment change propagates to children/members.
- `OrganizationService.ChangeParentForOrganization` copies parent type to child
  (`OrganizationService.cs:677`); guard at L482 `if (parentOrg.OrganizationType != HealthSystem)`.

### Web API exposure (Plinth)
- Web enum generated from `service.yaml:1225-1230`:
  ```yaml
  OrganizationType:
    type: string
    enum: [Local, LargeProviderGroup, HealthSystem]
  ```
- Generated C#: `Plinth/Models.generated.cs:34-43` (string-serialized via `[EnumMember]`).
- Domain ↔ web mapping (landmines #2/#3):
  - `Converters/Converters.cs:10-19` — `MapEnumToWebType` switch, `_ => throw new InvalidCastException`
  - `Web/Extensions/DtoMappings.cs:26-31` — dictionary `OrganizationTypeEnumByWebType`;
    `MapEnumToWebType` (L118-126) and `MapWebTypeToEnum` (L128-137) both throw on a missing key.
  - Both files carry the comment: *"Adding a value to this enum will be a breaking change in
    the API. Clients must be updated before returning the new value."*
- The endpoints the monolith relies on are the **org-membership** ones in `OrganizationImpl.cs`
  (`GetOrganizationMembershipForCloudPracticeId`, batch V3), whose responses carry `OrganizationType`.

## 2. Switch/throw landmines (a new enum value triggers these)

**provider-grouping (local — must be fixed before a MidMarket value can flow):**

| File:line | Construct | Throws |
|-----------|-----------|--------|
| `ProviderGrouping.Cron/Salesforce/SalesforceOrganizationService.cs:190-198` | switch on SF segment string | `throw new Exception("Unexpected Account Segment …")` |
| `ProviderGrouping/Converters/Converters.cs:10-18` | switch on `OrganizationType` | `throw new InvalidCastException("No web mapping…")` |
| `ProviderGrouping.Web/Extensions/DtoMappings.cs:26-31, 118-126` | dictionary `MapEnumToWebType` | `throw new InvalidCastException("No web mapping…")` |
| `ProviderGrouping.Web/Extensions/DtoMappings.cs:128-137` | dictionary `MapWebTypeToEnum` | `throw new InvalidCastException("No enum mapping…")` |

**Non-throwing but behavior-defining** — the HealthSystem-only `!= HealthSystem` checks in
the MonolithSyncLambda treat MidMarket like Local/LPG (i.e. MidMarket orgs are **not** synced
into the monolith strategic hierarchy). These do not throw, but confirm the behavior is
intended:
`MonolithSyncLambda/Handler.cs:169,182`; `MetadataChangeProcessor.cs:244,294`;
`MembershipChangeProcessor.cs:126`.

**Monolith (`zocdoc_web`) — the real landmine (already handled on default branch):**
`Provider/ZocDoc.Provider.Impl/Services/ProviderAccountSegment/ProviderAccountSegmentService.cs`
— `GetAccountSegment(OrganizationMembershipV3)` switches on `OrganizationType` with
`default: throw new Exception($"Unexpected Organization Type …")`. If POGS returns a value the
monolith doesn't handle, **the bootstrap throws**. This is why consumers must be updated
before producers emit the new value.

## 3. The monolith bootstrap link (confirmed via Glean)

The chain lives in `zocdoc_web` (the monolith) and `provider-profile`.

### AccountSegment enums (monolith's own copies, mirror OrganizationType)
- `zocdoc_web/ZocDoc.Constants/Provider/AccountSegment.cs` — `enum AccountSegment : short { … MidMarket = 4 }` (already present in index)
- `provider-profile/src/ProviderProfile.Shared/Enums/AccountSegment.cs` —
  `{ Unknown=0, Local=1, LargeProviderGroup=2, HealthSystem=3, MidMarket=4 }`
- `ZocBill.CommonModel.AccountSegment : byte { Local=1, Enterprise=2, HealthSystems=3, MidMarket=4 }`
  — backs the `ProviderAccountSegment` **SQL table** (the SQL source of truth)

### ProviderAccountSegmentService
- `GetAccountSegment(ProviderId)` — **SQL first**: `GetAccountSegmentFromSql(providerId)`; if a
  row exists it's trusted; only if absent → consult POGS → `GetAccountSegment(membership)`;
  fall back to `Local`.
- `GetAccountSegment(OrganizationMembershipV3)` — the POGS→AccountSegment switch:
  ```csharp
  case OrganizationType.Local:              return AccountSegment.Local;
  case OrganizationType.LargeProviderGroup: return AccountSegment.LargeProviderGroup;
  case OrganizationType.HealthSystem:       return AccountSegment.HealthSystem;
  case OrganizationType.MidMarket:          return AccountSegment.MidMarket;   // already in index
  default: throw new Exception($"Unexpected Organization Type {…}");
  ```

### Bootstrap emission — `ProviderPageBootstrapService` → `PracticeBootstrapDetails`
- `account_segment` = `GetAccountSegment((ProviderId)provider.Id).ToString()`
- `is_enterprise_practice` via `GetIsEnterprisePractice(ICachePractice)`:
  ```csharp
  // "Enterprise was renamed to Large Provider Group on 2021-10-04"
  var seg = _providerAccountSegmentService.GetAccountSegment((ProviderId)provider.Id);
  return _featureFlagChecker.IsOn(AbConfigs.Provider.ShouldBootstrapIsEnterprise) &&
         (seg == AccountSegment.LargeProviderGroup || seg == AccountSegment.MidMarket);
  ```
  → **`is_enterprise_practice` is AB-gated and true for LargeProviderGroup AND MidMarket, but
  NOT HealthSystem.** A separate home-page service defines enterprise as
  `HealthSystem || LargeProviderGroup || MidMarket` — so the definition differs by call site
  and MidMarket must be added at **each** site.

### Other monolith consumers that branch on AccountSegment
Each is a place to decide MidMarket behavior (all use equality checks, no throw — MidMarket
falls into the "else" unless addressed): OON opt-out modal (`== Local`), intake eligibility
(`isAccountSegmentHealthSystem` disables intake), sync-feature page, referral promo.

## 4. provider-join-service (self-signup) — NOT a segment source

- `SelfSignup/Models/Enums/SelfSignupHealthSystem.cs` is a tri-state lead questionnaire answer,
  **not** a segment: `enum SelfSignupHealthSystem { No=1, Yes=2, NotProvided=9999 }`.
- Captured on `SelfSignupLead.IsHealthSystem` (`SelfSignupLead.cs:118`), pushed to Salesforce
  as a lead field (`LeadSalesforceService.cs:119`). It does not assign an account segment.
- `PricingService.cs:112` `IsHealthSystemPrice = false` is a pricing flag, not segment-derived.
- **Conclusion:** self-signup does not influence the segment lifecycle. The real segment is
  assigned later by Salesforce ops → provider-grouping. No change needed unless product wants
  a new self-signup "MidMarket?" lead question (a new enum/lead field parallel to
  `SelfSignupHealthSystem`).

## 5. practice-user-permissions / practice-authorization-proxy — no segment-gated auth

- **practice-authorization-proxy:** zero references to OrganizationType/segment. Authorization
  does not depend on segment.
- **practice-user-permissions:** consumes provider-grouping via the published NuGet client
  (`Zocdoc.ProviderGrouping.Client.V1`). It uses org **hierarchy/membership** (org id, lineage)
  for sibling-practice access propagation — it **never branches on the `OrganizationType`
  value**. No segment-gated authorization logic exists. The fake hard-codes
  `OrganizationType.LargeProviderGroup` (`ProviderGroupingClientFake.cs:79,97,120`). When the
  web enum changes, this repo just needs the **client NuGet bumped** so the deserializer
  accepts the new value — no logic change.
