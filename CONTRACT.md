# Content Security — Storage-facing target facet

This bounded coordination contract derives from the approved [Content Security conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/content-security/services-record.md). Compatibility 1 target; not a complete owner contract, release or implementation claim. No new provider protocol or browser grant.

```ts
type Scope = {installationId:string;tenantId:string;groupId:string;consumer:string;dataRegion:string}
type Material = {owner:string;type:string;id:string;revision:string;sha256:string;size:number;contentType:string}
type EligibilityContext = {scope:Scope;actorRef:string;decisionRef:string;purpose:string;correlationId:string;deadline:string}
type Stage = 'storage-publication'|'storage-signed-delivery'|'storage-disclosure'
type EligibilityResult = {outcome:'eligible'|'ineligible'|'unknown'; material:Material;scope:Scope;
 stage:Stage;decisionRef:string;policyRevision:string;validUntil:string;assessmentRef?:string}
interface StorageEligibilityFacet {
 getEligibility(c:EligibilityContext,input:{material:Material;stage:Stage;assessmentRef?:string}):Promise<EligibilityResult>
}
```

This is a bounded projection of approved getEligibility, not permission to inspect or disclose. Trusted server context, source registration and exact immutable material required. Eligible only for current completed required checks bound to source/revision/digest, stage, scope, current policy and validity; missing, stale, omitted mandatory check, indicator, incomplete or unavailable returns unknown/ineligible, never pass. Content Security owns assessment, invalidation and technical eligibility; source owns use and publication authority, obtains the verdict independently then issues Files eligibility referencing source decision and qualified assessment. Storage verifies exact digest/size/type, revision, stage and current provenance, not scanner implementation. Protected staging for assessment may occur under independent admission/write authority and is not public custody. No Storage-to-Content Security runtime dependency; no cyclic custody, raw scanner output, secret URL or content in decision. Existing conceptual design governs all other interfaces.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers in the approved operating scope. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Comments Engine text assessment binding (target version 1)

Compatibility 1, target server-only projection for Comments Engine. This is additive to existing public interfaces and is not implementation or acceptance evidence. It is a reusable owner-supplied binding of the named conceptual operations, not a new browser endpoint, host business adapter or reverse dependency. No private imports.
 
```ts
type Id = string
type Token = string
type Instant = string
type Scope = { installationId: Id; ownership: 'installation' } |
  { installationId: Id; ownership: 'group'; tenantId: Id; groupId: Id }
type Resolution<T> = {status:'qualified';value:T;validUntil:Instant} |
  {status:'absent'|'denied'|'unknown'}
```

UUIDs canonical RFC 9562; tokens non-empty and at most 256 UTF-8 bytes; times UTC ISO 8601. Closed version-1 objects; reject malformed, unknown fields and mismatched scope. Caller/workload, permissions, current standing and assurance come from verified server context bound at composition, never a supplied ID or token. A qualified response expires at the earliest source, policy, evidence or authority expiry. Absent/denied/unknown never grants permission; conceal inaccessible existence. Bounded requests and deadlines; unknown commitment requires lookup/reconciliation of the original operation, never new-key retry. Independent test doubles reproduce permission, scope, expiry, invalidation, failure and uncertain outcomes; no production substitute.

The approved service design (section 3 requestAssessment, getEligibility, listInvalidations) owns technical findings; Comments Engine owns immutable text revision, its release and local moderation. Expose the `assessment-request`/assessment-query projection below from the composed Content Security service, bound once to the registered source workload. Use the existing source material-grant model; no raw unauthorised input, store or browser upload.

```ts
import type { RichTextNode } from '@nuxt-layers/rich-text'
type SafeBody = {format:'plain';body:string}|{format:'inline';body:RichTextNode[]}
type Assessment = { revisionId:Id; assessmentRef:Token; verdict:'clear'|'adverse'|'unknown';
 providerVersion:Token; checkVersion:Token; expiresAt:Instant; provenance:Token }
type CommentAssessmentInput = {revisionId:Id;scope:Scope;content:SafeBody;
 profile:Token;operationId:Id}
interface CommentAssessmentBinding {
 assess(input:CommentAssessmentInput):Promise<Resolution<Assessment>>
}
```

The binding validates exact canonical validated text or safe Inline tree, the registered immutable source revision, digest, size, profile, purpose, stage (pre-publication/revision release), and source disclosure grant before requesting assessment. Source text ≤8,000 Unicode scalars and 64 KiB encoded input; reject unsupported format or policy, no attachment/HTML or external fetch. Provider computes/verifies canonical material digest and scopes operationId to source and scope. Same key and intent recalls the original assessment; changed intent conflicts (denied), no duplicate work. Resolve the same ID via getAssessment/getEligibility on repeat; accepted or interrupted work yields unknown until terminal, current evidence exists. Map eligible/current complete required checks to clear; confirmed adverse/ineligible to adverse only with attributable current finding; pending, detector outage, stale, unqualified, incomplete or omitted required checks to unknown. Output references provider/check versions, exact revision and expiry; no detector details or body. For release, assess again against current effective profile, getEligibility and invalidations; do not use a historical clear. At-least-once invalidation requires recheck; source may retain pending or restricted state; never automatically publish. An assessment is not legal clearance, case disposition or source permission. Existing Storage-facing projection is unchanged.
