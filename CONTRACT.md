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
