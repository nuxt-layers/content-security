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
