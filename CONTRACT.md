# Content Security public contract

| Item | Target declaration |
|---|---|
| Package | `@nuxt-layers/content-security`, private development package version `0.0.0` (proposed, no package manifest yet) |
| Capability | ContentSecurity, platform service, compatibility 1 (`1.0.0-target`) |
| Status | Target contract for independent rebuild; no implementation, release or verification exists in this repository |
| Authority | Content Security conceptual design and governing architecture (see [RESOURCES.md](RESOURCES.md)) |

This is the integration handover, not an operational security guarantee. Normative behavioural requirements in §§1–7 are carried forward from the approved design, with concrete target declarations in §8. §9 preserves the existing Storage, UUID and Comments Engine facets. All other paths are private. A source owns its material, admission, exposure and enforcement; no assessment grants permission.

## Install and compose

After implementation and acceptance, use the normal Git dependency `github:nuxt-layers/content-security#master` and the accepted resolved commit in the lockfile. The headless server package exposes `@nuxt-layers/content-security/core` (and equivalent root export); no browser or Nuxt dependency is required for this mode. Optional Nuxt extension `@nuxt-layers/content-security/nuxt` provides the same service and optional workspace/HTTP surface; no direct private imports or duplicate runtime. The public `@nuxt-layers/content-security/contracts` entry exposes type-only declarations for independent consumption, including the top-level `StorageEligibilityFacet` and `CommentAssessmentBinding` aliases. No server runtime, scanner code, secret, browser grant or private imports are exposed by this entry. The target composition and lifecycle are defined in §8. No package is currently installable.

Content Security assesses untrusted content before admission or exposure and reassesses existing content when its risk changes. It provides reusable, qualified technical evidence, not permission to publish or a finding of illegality.

## 1. Purpose and ownership

The technical service is independently consumable as a server-side TypeScript service with isolated detector execution and an optional Nuxt operator workspace. Publishers, comments and reviews, Media, Marketplace, courses, imported data, mail and federated intake can use the same detection capability. Contributors receive understandable outcomes through the originating owner; authorised security operators manage coverage, reliability and technical corrections. Moderators receive evidence for their own decisions.

Content Security owns its check catalogue, effective assessment profiles, qualification of detector capabilities and intelligence, assessment requests, attempts, findings, evidence validity, reassessment, technical correction, provider isolation, minimal evidence and durable delivery records. The source owns each item, revision, variant, admission, exposure, access, enforcement and removal. Preserve CS-01–CS-16 throughout this specification.

| Responsibility outside the artefact | Owner |
|---|---|
| Source validation, injection protection, safe parsing, output encoding, sanitisation, content storage, admission, publication and removal | Originating capability; Rich Text and File Library support their documented processing functions |
| Original files, derivatives, metadata, private ingress and storage access | Source owner, Media and Storage as applicable |
| Case investigation, reports, contextual decisions, sanctions and appeals | Moderation; source owners enforce decisions |
| Identity, sessions, resource grants, group hierarchy and access decisions | IAM suite |
| Law, service classification, lawful processing, retention holds and required procedures | Legal Compliance, Privacy and the accountable installation/source authority |
| Effective governed settings, approval and change history | Configuration |
| Independent accountability, diagnostics, reporting and discovery | Audit, Logging, Reporting and Search respectively |
| Remote connector credentials, transfers and transport | Integrations; Federation owns peer exchange and remote receipt reconciliation |
| Infrastructure provision, backup custody, network and host security | Infrastructure and installation operator |

CS-01, CS-08, CS-13–16: technical evidence is limited to the named checks and material examined. A contributor, administrator, scanner, remote node or moderation decision cannot override a mandatory technical admission floor. Content Security neither edits source state nor assumes that lawful content is safe to execute. No service-side rendering of untrusted content, identity inference, blanket surveillance, universal guarantee of detection or compulsory weakening of encryption is permitted.

## 2. Functional design and lifecycle

### Admission, screening and exposure

CS-02, CS-03, CS-04, CS-09, CS-13–15: the trusted source ingress enforces its baseline controls on every relevant untrusted input, without a service request for every keystroke. Before normal storage, previews, search, publication, delivery or federation, the source binds a candidate to an immutable revision and digest; it submits the material and a trusted scope, purpose, intended audience and disclosure constraints. Use an ephemeral bounded stream or owner-controlled isolated inspection reference. The source must prevent mutation or ordinary access to the candidate during inspection. A reference is permission to inspect, not permission to forward.

Resolve the applicable check matrix using the actual format, all constituent parts, source policy, exposure, audience, jurisdiction, risk and enabled features. A known applicable mandatory check cannot be omitted or made optional by a caller, a tenant, provider cost or unavailability. Apply the union of platform, applicable legal, source and tenant mandatory requirements; conflicting or indeterminate requirements block the affected stage. Optional checks never satisfy a missing mandatory check. Classify each as B (source baseline), F (format mandatory), R (risk/policy mandatory) or O (optional). B is enforced by the source even when Content Security is absent.

Two distinct stages apply. **Admission** requires successful applicable F and admission-R checks, as well as the source's B checks. Temporary receipt is not admission. If the required assessment is incomplete, inconclusive, unsupported, stale, dangerous or failed, the candidate stays inaccessible only while bounded inspection is in progress; otherwise the source rejects it and destroys temporary material. No indefinite application quarantine of unadmitted bytes; exceptional legally required custody is segregated under qualified authority. **Exposure** requires current satisfactory admission evidence and all exposure-R checks plus independent source permission, business and moderation conditions. Previously admitted material may be held, restricted, replaced or removed by its owner. Admission or a named check pass is never publication approval.

| Check ID / family | Applies to; required stage and coverage |
|---|---|
| format-integrity | F, admission: every file/structured import; actual signature, permitted type, valid encoding, schema/structure, conflicting signatures/polyglots, truncation and encrypted/opaque portions. Unknown, disallowed or uninspectable required material is not clear. |
| malware | F, admission: all untrusted file bytes and inspectable constituents, including archives, derived files received from elsewhere and embedded objects; approved malware engine/intelligence, no executing the file. |
| active-content | F, admission: HTML/SVG, PDF, office documents, spreadsheets, templates, archives and other executable/structured formats; detect scripts, macros, dangerous embeddings, external references, XML entity expansion, formula risks and disguised active objects. Reject prohibited active features; the source may independently create an inert replacement and submit its new revision. |
| expansion-safety | F, admission: compressed/container formats, encoded payloads and images/media; bound decompression, depth, count, ratios, pixel/frame limits, traversal, links, parser and codec resource use; do not follow embedded instructions. |
| metadata-risk | F, admission: files with metadata; detect malformed or malicious metadata, embedded payloads and unsafe external references. R, exposure: sensitive location, identity and hidden data according to audience; source owns removal, and rechecks altered bytes. |
| link-threat | F, admission: links that a source intends to dereference; R, exposure: links in externally visible/user-to-user content. Check allowed scheme and canonical host, obscuration/confusables, phishing, malicious destination and redirect risk using qualified reputation and safe inspection. Report unverifiable mutable destinations; never promise future safety. |
| text-threat | R, admission where text is interpreted by tools or drives privileged processes; R, exposure for untrusted public/user-to-user text and other contexts required by policy. Detect suspicious injection/prompt/tool abuse indicators, malicious links, unsafe text, scams and harmful language; source still validates and safely renders independently. |
| image-safety | R, exposure for untrusted public/user-to-user imagery; R, admission where the source's safeguarding rules require it. Assess approved harmful-image categories, prohibited sexual material, graphic harm and applicable community profanity/offence; qualified known-hash matches, image classification and bounded OCR/QR evidence where required. No unsupported category or language is represented as examined. |
| harm-category | R, exposure for untrusted public/user-to-user or child-accessible material and other legally or policy-mandated contexts: modality-specific indicators for child sexual exploitation and abuse, grooming, non-consensual intimate imagery (including synthetic), threats, violence, extremist content, harassment, stalking/coercion, hate/incitement, self-harm encouragement, fraud, phishing, blackmail, doxxing, prohibited trade and exploitation. Support audio/video/transcripts where enabled and qualified; no inference of guilt, age, identity or intent from a signal. |
| community-category | R where the applicable community policy requires, otherwise O for an expressly authorised purpose: profanity/offence, spam, impersonation, manipulated provenance, coordinated abuse and other declared community indicators. Distinguish legal duties from community rules; preserve legitimate contextual discussion and educational/support content. |
| sensitive-disclosure | R where required by source purpose and audience, otherwise O: exposed secrets, personal data, confidential information, hidden text/metadata and approved data-loss indicators. No general profiling or inspection of unrelated private content. |
| external-provenance | F, admission for imported/federated material whose asserted provenance is relied upon: authenticate permitted source, signature where applicable, scope, digest, revision, replay and revocation; remote evidence never replaces local mandatory checks. |

Default format coverage is UTF-8 plain text, Markdown, structured JSON/CSV, URLs, JPEG, PNG, WebP, AVIF, HEIC and PDF. Support inspected office documents/spreadsheets/presentations, SVG, archives and audio/video when the source enables these formats and every mandatory applicable detector is qualified; otherwise explicitly refuse the affected format. Content Security must expose the effective matrix including unavailable coverage, not silently narrow it. For private ordinary forms, require B and any applicable F or interpreter safety checks, not universal semantic screening or third-party transfer. For public and user-to-user content, require the relevant exposure checks above, with service/audience-specific category and language coverage resolved by the responsible authority. Group/member content uses its actual audience and risk, never assumes private means safe. For encrypted content without authorised plaintext access, report not-accessible; no backdoor, forced decryption or implied clearance. Policy determines whether that particular use is permitted without inspection, never bypasses a mandatory check.

Each check definition declares identifier, version, purpose, eligible formats/languages, stage, tier, input requirements, supported categories, possible findings, allowed disclosure, freshness and capability qualification. Technical structural checks use deterministic documented rules. For probabilistic checks define category-specific decision thresholds and uncertainty bands against representative validated data, including false-positive and false-negative limits approved by the responsible authority before activation. Do not invent universally valid confidence thresholds. A validated no-match result is clear only for that detector's declared coverage. Scores, when supplied, use a documented scale and calibration, not an unexplained probability of illegality. Unsupported languages, partial extraction, unknown provider confidence or ambiguous classifications are explicit; never coerce them to clear. A required check can be not applicable only on a recorded rule-backed determination, not missing data.

Providers must be qualified by modality/category/language, format, version, licence, dataset provenance, freshness, test corpus and known limitations, confidentiality, legal processing region, retention/deletion, security, throughput, cost, and exit arrangements. Support local structural and malware detection without external transfer, with an isolated qualified malware engine mandatory for file intake. No single external classifier is mandated. If no qualified detector covers a required semantic check, the corresponding exposure is unavailable; the service can continue other eligible work. Verify signed or otherwise authenticated intelligence with anti-rollback and expiry; reject corrupted/poisoned updates. Independently requalify replacement detectors, keep earlier findings historically accurate, and invalidate affected evidence on material change.

### Assessment execution and current evidence

CS-05, CS-07, CS-11, CS-12, CS-16: accept requests durably only after authority, scope, input and effective-profile validation, capacity reservation and required recording. Return accepted/pending, not a result. Support immediate bounded evaluation via the same durable lifecycle and an asynchronous job receipt; the caller may wait at most the configured short wait and then query the same job. Before any external transfer, recheck authority, recipient, purpose, approved categories, data minimisation, processing locality and retention. Verify the complete material digest while reading; an incomplete read or mismatch invalidates the attempt. Do not fetch arbitrary caller-supplied URLs as material references. An approved isolated network detector may resolve a link threat with restricted egress and redirect revalidation.

Job states: accepted → running → completed, failed, cancelled or expired. Accepted/running may enter retry-wait and return to running; a cancellation request prevents new work, records any in-flight uncertainty and reaches cancelled only after work is stopped or irrevocably fenced. Completion means a committed assessment containing every planned check outcome, not that they passed. Failed/expired/cancelled jobs retain qualified partial evidence and never provide clearance. A late attempt cannot overwrite a terminal result; leases and fencing prevent stale workers from committing. Status and material validity are independent: evidence may be current, stale, revoked or superseded; terminal jobs remain historical. Validity expires at the earliest policy/check/intelligence/provider/authorisation applicability deadline, or immediately on a material change. Every query used for gating re-evaluates these bindings, not just a stored flag.

Per-check outcomes: clear, indicator, inconclusive, unsupported, not-accessible, not-run, not-applicable, error. Overall decision for the requested stage: satisfied (all applicable mandatory checks clear and current, or explicitly not-applicable), indicator (at least one mandatory check flagged), incomplete (any mandatory check unknown/missing/failed/stale or not current); include separate optional findings and completeness. An indicator and incomplete coverage can coexist; report both, with indicator taking display precedence. No result can be satisfied on an empty applicable set unless the effective profile explicitly establishes no service checks required. A source may apply stricter rules, but may never convert incomplete or flagged mandatory checks to clearance. A moderation challenge requests reassessment or refers evidence; it cannot rewrite a finding. Correct inaccurate scope, provider metadata or technical errors by append-only correction and revocation, link a new assessment, preserve the old outcome as historical and notify affected owners.

The request-response eligibility operation takes the exact owner/resource/revision/digest, stage and current trusted context; returns qualified evidence and expiry or missing/stale/indicator/incomplete. Source owners enforce the current decision against the same immutable revision at their own commit boundary, detect relevant policy/validity revisions changing between check and commit, and reconcile invalidations after commitment. A receipt is not a transferable access token. No distributed atomic transaction with a source or provider is implied; if the source cannot establish current evidence for its action, refuse it. Every receiver of federated content checks its own policy, digest and authority independently; withdrawal and remote removal receipts are not scan results.

On policy, audience, content/variant, entitlement, permission, URL destination, intelligence, provider compromise, restoration or expiry change, immediately mark affected evidence invalid where known, refuse its reuse, and schedule or request a new inspection. Maintain a durable owner-scoped invalidation sequence and a query for reconciliation so lost messages cannot maintain false clearance. For admitted content, source decides its own hold/removal while obtaining new evidence. A new assessment never silently reuses old bytes; owner must furnish an authorised current snapshot. Default renewal: request reassessment before expiry where owner permits, otherwise emit reassessment-required. Mutable URL observations expire after at most one hour; other evidence at most 24 hours, subject to shorter required limits. Profiles can extend neither cap for admission/exposure; a historical record is not a renewed result.

### Durable information

Own PostgreSQL schema `content_security` and its migrations, records and outbox. All durable identifiers are opaque, unique within installation, generated through the designated UUID contract; every scoped reference is additionally bound to installation, tenant and owner. UTC instants use Clock, elapsed deadlines use monotonic duration; store milliseconds or finer without fabricating precision. Use closed value sets, canonical versioned interchange and bounded UTF-8 identifiers (1–128 characters unless stated). Unless stated otherwise fields are required; optional values are omitted. No raw content, provider response, secret, actual URL, unredacted excerpt, content filename or harmful image in persistent assessment records. Digests are restricted personal/confidential information where linkable; use algorithm-labelled cryptographic digest of exact bytes (SHA-256 minimum approved baseline); do not use a digest as authorisation.

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| Scope | installation ID, tenant ID, source-owner ID, owner resource class and opaque resource ID, optional organisation/group/account references | 1 per request and record | Host establishes scope and source validates resource relationship; platform-owned resources have explicit installation scope, never null tenant wildcard. |
| Material | revision ID, digest algorithm/value, declared format, byte count, optional BCP 47 language, immutable part manifest of ID/type/digest/size | 1; 0–100 parts | Exact bytes and constituent mapping supplied by source; service verifies actual format, length and digest; no untrusted embedded authority. |
| AssessmentRequest | ID, Scope, Material, stage, purpose code, audience (private, restricted, public, federated), jurisdiction/policy applicability reference, profile revision, trusted actor/service reference, disclosure constraint reference, correlation ID, idempotency key, acceptedAt, deadline, optional prior assessment ID | 1 | Trusted caller; intent fixed at acceptance, canonical request fingerprint; ephemeral inspection reference is separately protected and expires. |
| InspectionGrant | request ID, source-controlled opaque read reference, expiry, allowed purpose/recipient, transfer constraints, status | 0–1 per attempt | Short-lived, one request and exact material, no persistent bearer secret; source owns bytes. |
| Job | request ID, state, state revision, attempt count, nextDue, optional startedAt/completedAt, lease generation and expiry, optional cancellation request, progress (planned/finished checks), safe failure code | 1 | Service owns monotonic state, bounded counts, no time inference from lease alone. |
| Attempt | ID, job ID, ordinal, detector assignment/version, startedAt, optional endAt, status (running/succeeded/failed/uncertain/cancelled/fenced), optional provider receipt reference, safe failure code, metered units | 0–3 per job execution; per-check child attempts as needed within same budget | Provenance and usage; no arbitrary payload. |
| CheckDefinition | check ID, version, tier, stage, format/language/category sets, input limits, applicability conditions, evaluator type, result taxonomy, disclosure class, max validity | 1 per catalogue revision | Immutable version; approved baseline and qualified extensions; no arbitrary executable rules from configuration. |
| ProfileRevision | ID/revision, owner scope, applicability predicates (format, audience, purpose, jurisdiction/risk), mandatory/optional check IDs and versions, approved detector/threshold revisions, limits, effective interval, policy/approval references | 1 per activation | Content Security validates effective settings from Configuration; provenance, not a second settings authority. |
| DetectorQualification | ID, version, local/external mode, approved formats/languages/categories, dataset/model/check versions, calibration/quality evidence references, region/transfer/retention/deletion terms references, freshness deadline, limits/cost, qualification status (pending/active/isolated/retired), approval/effective revision | 1 per qualified version | Provider reports are untrusted until validated; secrets remain with Integrations/host. |
| Assessment | ID, job/request ID, Scope/Material reference, stage/profile revision, check findings, overall indicator/completeness/decision, validity state, accepted/completed/effective/validUntil timestamps, invalidation sequence, optional prior/correction references | 0–1 terminal assessment per job | Immutable evidence with separate current-validity projection; source action is not recorded as service outcome. |
| Finding | assessment ID, check ID/version, applicability reason, outcome, category/severity where supported, detector/dataset/model versions, observedAt, validity limit, supported coverage, limitations, optional calibrated score and restricted evidence reference, error code if applicable | exactly 1 per planned check | Named-check evidence, provenance and omissions explicit. Scores finite and scale-qualified; not-run and not-applicable need reasons. |
| Invalidation / Correction | ID, assessment ID or affected qualification/profile/resource scope, sequence, reason, actor, effectiveAt, optional replacement ID, evidence/approval reference | 0–many | Append-only, idempotent invalidation; never erases historical qualification. |
| EvidenceCustody | opaque reference, assessment ID, purpose, classification, responsible custodian, access constraints, expiry, hold reference if applicable, provider/deletion receipt status | 0–many, exceptional only | Source or lawful specialist custodian owns material; service stores restricted pointers, not a copy. |
| Delivery / disposition | event ID, type/version, scope, aggregate ID/revision, correlation, createdAt, publication/receipt state, attempts, nextDue, optional failure or authorised hold/deletion receipt reference | 0–many | Durable outbox, audit handoff, disclosure, deletion and provider reconciliation records; independent sink acceptance distinguished. |

Foreign keys preserve job/request/finding/assessment relationships in scope; external references require public owner validation, not cross-owner joins. Unique (scope, idempotency key) and per-job terminal assessment enforce replay consistency; identical replay returns prior receipt, different fingerprint conflicts. Concurrent cancellation, retry and completion compare state revision; one committed transition wins. Atomic owner transaction includes job transition, findings or validity change, required source evidence intent and outbox. No scanner can write another owner's schema. Queries, indexes, uniqueness, storage and worker fairness are scope-aware; apply owner-scoped roles and RLS under the Persistence and Security standards. Read models are rebuildable; no private database reads, shared scanner corpus or cross-tenant digest-existence oracle.

### Retention, asynchronous work and recovery

Temporary inspection grants and copies expire by job deadline, maximum 15 minutes from acceptance by default; a profile may allow up to 60 minutes for qualified large-format work within the source's isolated buffer limits. Destroy on completion, rejection, cancellation or expiry; recover abandoned grants and verify disposition independently. No ordinary evidence retention extension retains bytes. Default request, findings, invalidations and minimal idempotency history retention is 90 days from terminal state; preserve invalidation reconciliation and non-sensitive aggregate sequence until owners have caught up or are explicitly required to refresh. Default delivery and usage detail retention is 30 days after terminal acknowledgement, except unresolved obligations remain until reconciled. Exceptional evidence references default to 30 days, or shorter lawful period; raw evidence is outside normal storage and only under separate authority. A lawful hold suspends only affected deletion with review and expiry; the Privacy/Legal authority can require shorter or justified longer approved periods. Never delete independently owned audit evidence through this service.

Run durable work with bounded leases, retries and recovery: retry eligible transient errors at 5 and 30 seconds with jitter (maximum three attempts including initial); honour provider Retry-After only within the job deadline. Do not blindly repeat uncertain external submission; reconcile its provider idempotency/receipt first, or record uncertainty and stop. Run due work and expiry checks at least every minute, purge expired temporary access every minute, reconcile pending delivery/provider receipts every five minutes, review expired qualifications daily, and purge eligible metadata daily. Each task uses scope and a unique due occurrence, skips/fences overlap, resumes missed work and checkpoints bounded pages. Expiry at query time is independent of sweep timing. Source deletion and permission revocation invalidate immediately on trusted notice; source remains responsible for enforcement pending delivery. On restart reconcile leases, candidate availability, state revisions, audit and outbox receipts and provider uncertainty before resuming; do not restore expired grants or replay deleted raw material. Privacy export/deletion queries operate within authorised resource, tenant, group or account scope, report deleted, retained with authority, pending and unknown separately; send required provider deletion requests and retain qualified receipts. Restore to independent target, reconcile erasure/holds, expiry, revocations, provider revisions, sequence and source references before serving; fail closed on unavailable authoritative state. Migrate versioned records preserving historical meaning and validity; never invent old detector evidence or re-enable stale findings.

### Operational bounds

Default limits: text/JSON/CSV 1 MiB per assessment; file 50 MiB, total 100 MiB; 100 parts and 100 links; archive depth 3, 1,000 entries, expanded total 200 MiB and expansion ratio 20:1; image 40 megapixels; bounded media profile up to 10 minutes, 50 MiB, with qualified full coverage. Do not truncate material and claim full inspection. Profiles may reduce these limits; approved larger formats require bounded isolated resource budgets and separate acceptance, not silent limit increases. Link checks allow at most five redirects, five seconds per network observation, no private/local/link-local/metadata endpoints, no arbitrary ports, credentials or protocol downgrade. Default 5-second inline wait maximum; per check 30 seconds, total job 120 seconds for ordinary material and up to 15 minutes for qualified large work. Stop on deadline; no hidden queue beyond deadline. Default 4 running jobs and 100 queued per tenant; 32 running and 1,000 queued per installation, subject to available allocated resources; per principal 20 requests/minute with burst 10; charge provider calls and expanded bytes against scoped quotas before dispatch. Limits are per installation, not per process replica. Fair scheduling and bounded queues prevent one tenant monopolising workers. No unbounded recursion, fan-out or per-request retries.

On a reference deployment with 4 vCPU, 8 GiB RAM and scoped PostgreSQL, under 10 accepted requests/s, 20 concurrent clients and 10,000 stored assessments, durable submit/status/eligibility p95 ≤250 ms excluding deliberate wait or detector execution; local 64 KiB text structural checks p95 ≤1 second and 10 MiB file malware/format checks p95 ≤15 seconds with a qualified engine, at 4 concurrent jobs. External and large media timings have explicit qualified limits rather than guaranteed provider latency. Report queue age, rejection and saturation; load shedding returns retry advice without accepting unpersisted work. Measure using representative benign and safely simulated hostile inputs; no throughput target weakens checks. Scale stateless admission/query processes and isolated workers independently, with shared durable leases, quotas and revocation state. No dependency or engine failure produces false clearance.

## 3. Public interfaces

The following target operations are stable semantic contracts, with concrete signatures in §8, not claims of implemented exports. Core commands and queries are asynchronous because state/authority is durable; pure catalogue and schema validation may be synchronous. Each returns a typed success with committed state/revision and operation correlation, or a normalised error with explicit outcome certainty. Accepted job receipts contain job ID, scope, state, acceptedAt, deadline and status link/reference. Mutations require idempotency key and, for existing mutable records, expected revision; read projections are authorised and minimised. Versioned JSON uses the common Information architecture definitions; reject unknown incompatible versions, unknown enum values and malformed fields. HTTP adapter is server-only and optional by deployment; when selected it maps exactly to these commands and queries, with the same authority and required procedures. No raw candidate upload route: the source owns ingress; use trusted material grant through the typed service or authenticated server-to-server HTTP.

Permissions below are suffixes of `content-security.`; the full identifiers are defined in §4. IDs in paths are opaque, never authority. List filters: own authorised scope/resource, state, validity, check/category (restricted), profile, detector, accepted/completed time interval; stable default newest acceptedAt then ID, alternative oldest or state then ID. Cursor is opaque, scope/filter/sort-bound; default 25, max 100; no global hidden counts. Bulk requests use at most 100 explicit authorised IDs, per-item outcomes, no cross-scope batch or implicit transaction across sources.

| Typed operation | HTTP method and path (under /api/content-security) | Permission | Input → Output |
|---|---|---|---|
| requestAssessment | POST /assessments | assess | AssessmentRequest intent, material/grant, key, optional wait ≤5s → accepted receipt or committed Assessment; reject invalid scope or unavailable mandatory admission prerequisites |
| getAssessment | GET /assessments/:id | read | ID → authorised job, findings, current validity and completeness projection |
| listAssessments | GET /assessments | read | filters/cursor → page of safe summaries |
| getEligibility | POST /eligibility | assess | Scope, exact Material, stage, trusted policy context, optional assessment ID → current decision, required/omitted checks, expiry, reason, evidence revision; read-only |
| cancelAssessment | POST /assessments/:id/cancel | cancel | ID, expected revision/key/reason → cancellation state, certainty; no claim of provider termination without receipt |
| reassess | POST /assessments/:id/reassess | assess | prior ID, current material/grant, purpose, key → new receipt linked to prior; no automatic reuse of inaccessible bytes |
| invalidateEvidence | POST /invalidations | invalidate | resource/assessment or qualified detector/profile scope, reason, expected revision/key → committed invalidation sequence and affected-scope receipt |
| listInvalidations | GET /invalidations | read | owner scope, after sequence, cursor → ordered changes/watermark or refresh-required |
| correctEvidence | POST /assessments/:id/corrections | correct | reason, evidence/approval reference, expected revision/key → immutable correction + revocation receipt; reassessment separately |
| getCoverage | GET /coverage | coverage.read | scope, modality/audience/stage → effective profiles/checks, support, limits, qualification expiry, safe readiness |
| getTechnicalEvidence | GET /assessments/:id/evidence | evidence.read | ID, purpose/case reference → minimised restricted evidence/provenance, permitted custodian reference only if separately authorised |
| listQualifications | GET /qualifications | operate | filters/cursor → scope-safe provider capabilities, status, quality/usage and expiry |
| qualifyDetector | POST /qualifications | configure | immutable qualification proposal, approved evidence and Configuration revision, key → recorded validation/activation result or refused; no live secret input |
| isolateDetector | POST /qualifications/:id/isolate | isolate | ID, reason, expected revision/key → isolated qualification, invalidation receipt, affected coverage |
| validateProfile | POST /profiles/validate | configure | proposed profile and authorised scope → field validation, coverage/floor conflicts and activation readiness, no activation |
| activateProfile | POST /profiles/activate | configure | Configuration-approved revision, procedure receipt, key → effective revision or refused; no independent settings mutation |
| getOperations | GET /operations | operate | own authorised scope → queue, capacity, health, delivery lag, usage and reconciliation status |
| reconcileWork | POST /operations/reconcile | operate | scope, bounded job/receipt IDs, key/reason → scheduled reconciliation receipt and per-item state |
| getReport | GET /reports | report | authorised filters, measures, dimensions, interval/cursor → qualified aggregate page, freshness and coverage |
| exportAssessments | POST /exports | export | scope/filter/purpose, format, key → bounded authorised export job receipt; query/download via getExport |
| getExport | GET /exports/:id | export | export ID → state/expiry or protected stream of approved JSON/CSV, no raw content |
| exportPrivacyData | POST /privacy/exports | privacy | authorised scope/subject reference, purpose/key → protected export receipt with data/omissions |
| disposePrivacyData | POST /privacy/disposals | privacy | authorised scope/subject, legal instruction/hold reference, key → durable disposition receipt with retained/pending/unknown counts |
| getDisposition | GET /privacy/disposals/:id | privacy | disposition ID → qualified status/receipts |
| getCatalogue | GET /catalogue | coverage.read | supported version → safe check definitions, category/format and error/message references, excluding sensitive techniques |

Export jobs use the same durable state/limits; maximum 10,000 authorised records per export, page internally, protected stream expires after 15 minutes, CSV neutralises formulas, JSON preserves versions and omissions; no raw content, secrets or unrestricted detector data. No import of historical findings as current clearance; accept remote evidence as qualified input only. Owner-verified portable records retain original provenance and do not assert foreign authority. Privacy exports may cover an authorised data subject across permitted scopes only via the Privacy authority, not unrestricted operator queries. A source can retrieve its own results without querying a reporting index.

HTTP requires authenticated server context, CSRF controls for interactive sessions, content type and bounded JSON (64 KiB metadata; material through owner grant), no-store responses, typed/HTTP equivalence and generic non-disclosing absent/unauthorised resource handling. Use 202 for accepted/in progress, 200 for committed query or result, 400 invalid, 401 unauthenticated, 403 forbidden/step-up as appropriate, 404 for absent or concealed resource, 409 conflicts, 429 limits, 503 unavailable, 500 unexpected. A timeout or lost response does not establish rejection; replay same key or query receipt. RFC 9457 problem details contain only approved public error projection; never use HTTP success alone to represent safety.

### Errors

Use the designated schema-1 error-normalisation catalogue: source `content-security`, input tokens matching the stable codes below, message keys `content-security.error.<suffix>`, category as stated, severity warning for invalid/conflict/throttled, error for unavailable/internal/authority failures, critical for detected security compromise. Shared default retry no for invalid, forbidden and not_found; conditional for unavailable/conflict/throttled and unauthenticated after renewed authority, unknown for unexpected. Only source-established committed/not_committed/rejected/failed/cancelled/timed_out/uncertain outcomes may be asserted; otherwise unknown. Errors do not replace check outcomes. Stable suffixes are the following full codes prefixed `content-security.`.

| Code suffix | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| invalid-input, invalid-format, invalid-scope | invalid; malformed data, unsupported request shape or scope | rejected, correct input | matching key; no input echo |
| unauthenticated, forbidden, assurance-required | unauthenticated / forbidden / forbidden; missing identity, denied or step-up | rejected; reauthenticate or obtain legitimate authority | matching safe key; conceal resource existence |
| not-found | not_found; absent or concealed | rejected, no | generic not-found |
| revision-conflict, idempotency-conflict, stale-evidence | conflict; state/digest/decision changed or conflicting replay | rejected, refresh/reconcile, use new key only for new intent | matching key |
| unsupported-check, material-inaccessible, disclosure-denied | unavailable / unavailable / forbidden; necessary coverage/access absent | rejected or incomplete finding; retry only after prerequisite changes | matching key; no restricted details |
| invalid-profile, qualification-invalid, procedure-incomplete | invalid / invalid / forbidden; invalid floors or missing approval | rejected, correct or complete procedure | matching key |
| limit-exceeded, capacity-exhausted, budget-exhausted | invalid / throttled / throttled | rejected, reduce input or wait for budget | matching key; bounded retry hint |
| authority-unavailable, configuration-unavailable, time-unavailable, persistence-unavailable, audit-unavailable, detector-unavailable, queue-unavailable, integration-unavailable | unavailable; required port unavailable | rejected/not_committed or uncertain; reconcile first if needed | matching key; public generic dependency message |
| deadline-exceeded, provider-uncertain, disposition-uncertain | unavailable; deadline or unconfirmed remote outcome | timed_out/uncertain, reconcile before repeat | matching key; no remote payload |
| integrity-failed, security-isolated | conflict / unavailable; digest mismatch or detector isolation | failed/rejected; new verified input or requalification | matching key, restricted detail only |
| internal | internal; known internal fault | unknown unless established, reconcile | generic internal |
 
Unknown, malformed or unmapped faults use `unclassified` and `error.unclassified`. Never inspect arbitrary exception objects or expose raw scanner messages, stack traces, credentials, paths, content or sensitive cause references. Use approved diagnostic projections separately.

### Events, reporting and evidence

Publish only committed versioned facts via durable outbox, using Message Queue. Common envelope: event ID, schema version, source, installation and scoped resource/assessment reference, aggregate sequence/revision, correlation/causation, occurredAt (Clock), type and minimised payload. All events at least once; deduplicate by event ID, ignore older sequence for current projection, reconcile gaps via public query, never infer consumer enforcement from delivery. Restrict routing by scope and purpose; no raw content or scores in ordinary bus messages.

| Event | Trigger and payload beyond common envelope |
|---|---|
| AssessmentAccepted | durable job accepted; ID, stage, deadline |
| AssessmentCompleted | terminal assessment committed; outcome/coverage summary, validity revision and expiry |
| AssessmentInterrupted | failed/cancelled/expired terminal job; reason and qualified uncertainty |
| AssessmentInvalidated | stale/revoked/superseded; scope/reason, sequence and replacement reference if known |
| ReassessmentRequired | due or newly invalidated evidence; source, revision and due reason |
| DetectorQualificationChanged | approved activation/isolation/retirement; qualification/version, affected coverage |
| ProfileActivated | effective revision and applicable scope |
| EvidenceCorrected | correction ID, prior and replacement references, reason class |
| DispositionChanged | authorised deletion/hold/export or remote deletion status; qualified counts and receipt reference |

Consume source change/deletion/revocation, Configuration activation, qualified intelligence updates, Scheduler due work and Moderation scoped requests via authenticated, versioned, deduplicated inputs; validate authority and current facts before applying. Unknown schema or untrusted message is quarantined as metadata and rejected, never treated as a new command. Replay only authorised scoped history; query authoritative current state after replay. Delivery failures do not undo committed domain state; keep retrying within delivery policy, signal lag and require reconciliation. Source must use current eligibility, not an event alone.

Native authorised reporting: assessment and check volumes, outcome/unknown rates, coverage, provider capability/health, queue age, latency percentiles, retry/failure/cancellation rates, expiry/invalidation counts, disclosure/deletion status, resource and provider usage/cost (qualified units/currency), sampled confirmed false-positive/negative quality based on authorised technical review or Moderation feedback with denominators and uncertainty. Dimensions: time, authorised owner/tenant, stage, modality, profile, check/category, provider/version and result; never individual risk ranking, cross-tenant digest counts or unrestricted small-cell sensitive category breakdown. Suppress category cells below 10 in broad aggregate views, including differencing protection; individual evidence requires evidence permission and purpose. Use time intervals from Clock, report generatedAt, source watermark, coverage, denominator, missing data and lag; authoritative native queries remain available if Reporting is absent. Contribute minimised definitions/read data to Reporting through its public contract, not an independent report engine or unrestricted Search index. Cache only bounded non-sensitive catalogue/configuration snapshots and aggregates keyed by installation, authorised scope, policy/version and visibility; invalidation on scope/config/qualification changes, aggregate max age 60 seconds, show as-of; never cache an authorisation or reuse clearance from cache. Loss of Caching recomputes or refuses under normal capacity limits, never changes truth.

## 4. Roles, permissions and data protection

Permissions are declared below; IAM owns roles, membership, entitlement, authentication, assurance and delegation. Resolve the active installation and tenant from trusted host context, never request fields alone. Source principals need an explicit resource grant and source binding; human users use the source capability's own actions, not a general scanner entitlement. Personal/group/org resources retain source-owner boundaries, and parent hierarchy, platform role or public visibility do not grant sensitive evidence. No cross-tenant querying, deduplication, cache reuse or provider correlation. Platform operational aggregate may span authorised installation scopes only via a separately granted aggregate authority and suppression; no raw or tenant evidence access by default. Cross-installation exchange requires independently authenticated receiver, explicit purpose and policy; never share private source bytes or inherit permissions.

| Permission (content-security. prefix) | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| assess | submit, reassess, eligibility | source-bound resource and scope | trusted service or explicitly delegated reviewer; source grant and purpose |
| read | status, list and invalidation reconciliation | granted resource/owner scope | safe projection; no sensitive findings by default |
| cancel | stop owned job | granted job | actor with current source authority or operator explicitly delegated |
| invalidate | revoke scoped evidence | source resource or qualified detector/profile scope | source for its items; operator for assigned qualification |
| correct | technical correction | assessment | specialist authority, reason, independently approved correction |
| evidence.read | restricted evidence | case/resource and purpose | current grant, recent phishing-resistant authentication, audit before disclosure; separate custody authority |
| coverage.read | supported checks and catalogue | authorised scope | source/operator, omit detection internals |
| operate | queue, health, reconciliation | assigned operational scope | no raw material or implicit evidence access |
| configure | qualify/activate profiles | assigned scope | Configuration approval, recent phishing-resistant assurance, separation of proposal and approval |
| isolate | emergency detector isolation | assigned qualification scope | recent phishing-resistant assurance, accountable emergency procedure and review; no weaken-floor privilege |
| report | qualified aggregates | granted reporting scope | minimise/suppress restricted categories |
| export | protected assessment export | granted scope/purpose | recent phishing-resistant assurance, audit disclosure |
| privacy | rights/disposal operations | expressly authorised subject/scope | Privacy/Legal instruction, recent phishing-resistant assurance, required approval |

Apply IAM's governing recency and risk rules; for high-risk human actions additionally require authentication within 10 minutes and phishing-resistant assurance, or stronger applicable policy. Non-human actors use narrowly scoped authenticated service identity, not simulated human assurance; high-risk human approval must be verifiably linked. Validate authority before material read, dispatch/transfer, disclosure and command commitment; revocation fences work and denies subsequent access. Direct typed/HTTP/API Gateway invocation cannot bypass required procedures. Fail closed when required authority, policy, trusted time/assurance or independent audit prerequisite is unavailable. CS-10: contributors receive safe category/next-step messages through source owners, with contextual review/challenge route; do not reveal classifier signatures, hash databases, thresholds, evasion methods, unrelated content or reporter identity.

Use segregated least-privilege scanning workers with no execution of submitted code, read-only necessary resources, bounded CPU/memory/time, ephemeral storage, no host/admin credentials or general network; outbound traffic denied except approved destination/connector, DNS resolution and every redirect revalidated against SSRF and rebinding, safe protocol and certificate verification. Treat parser, archive, OCR, model prompt and provider output as hostile; no model tool authority, untrusted active rendering, arbitrary callback or command execution. Scan and validate derivatives independently where required. Protect transfer and stored metadata with governing approved cryptography and key custody; no raw secrets in configuration, logs, URLs or provider payload beyond strictly authorised material. Isolate suspect engines and invalidate their affected evidence; emergency action retains mandatory floors and produces accountable incident/rollback review, never substitutes an unqualified engine.

Respect UK GDPR, Data Protection Act 2018 as amended, EU GDPR where applicable and local lawful processing requirements: purpose limitation, minimisation, data protection by design, rights, processing/transfer restrictions and DPIA for high-risk processing. Obtain qualified authority for special-category or criminal-offence data, children's data and exceptionally retained suspected illegal material. Consent is not assumed or universally required. UK Online Safety Act duties apply to in-scope services under their assessed service, audience and risk; EU Digital Services Act obligations depend on service and jurisdiction. Legal Compliance supplies applicability and policy, not a generic legal label from classifier output; Moderation/source own notice/action, complaints and lawful enforcement. No assertion of statutory compliance from scanning alone. Apply current approved OWASP ASVS 5.0 L2 and relevant L3 file-handling, validation, API and isolation controls, governing cryptographic and security standards; see the normative and informative entries in [RESOURCES.md](RESOURCES.md). Re-establish applicable duties and provider conditions before activating a jurisdiction-specific profile.

### Accountability and diagnostics

Audit owns independent custody. Supply versioned source event types `content-security.assessment-accepted`, `assessment-completed`, `assessment-interrupted`, `evidence-invalidated`, `evidence-corrected`, `restricted-evidence-accessed`, `disclosure-authorised`, `disclosure-failed`, `exported`, `disposition-changed`, `profile-activated`, `detector-qualified`, `detector-isolated`, `reconciliation-performed` and `authority-denied` (all with same prefix). Include actor/service, action, resource/scope, trusted time, correlation, version, purpose/approval, outcome/certainty and independent receipt status; never include bytes, provider secrets or attack-enabling detail. High-risk configuration, restricted disclosure, exceptional custody and privacy mutations require their mandated audit gate before effect; refuse if unavailable. For already committed work preserve durable audit intent and reconcile independent acceptance; a later audit outage does not undo committed findings or justify inventing receipts. Authorised audit query access belongs to Audit.

Logging codes with same prefix: `job-started`, `job-finished`, `job-retried`, `job-expired` (info; warning on retry/expiry), `capacity-limited`, `coverage-incomplete`, `provider-timeout`, `delivery-delayed`, `stale-evidence` (warning), `dependency-failed`, `persistence-failed`, `reconciliation-failed`, `disposition-uncertain`, `unexpected-failure` (error), `integrity-violation`, `detector-compromised`, `unauthorised-disclosure` (critical). Include approved opaque correlation, operation, scoped identifiers where permitted, duration, state, safe error code, detector/version and resource counts; never content, URL, digest, arbitrary provider text or credentials. Logging failure is separately signalled through bounded non-recursive health diagnostics and does not undo committed work. Health/readiness, counters, latency, queue lag, lease recovery, coverage freshness, provider budget, audit/delivery lag and isolation state are observable via safe operational signals; only qualified status, never healthy inferred from a running process.

## 5. Dependencies and composition

Apply accepted ADR-0001/0002/0005/0009/0011/0012/0016/0017/0018/0019/0020/0022, Architecture, Capability, Security, Privacy, Identity and Access, Engineering, Composition and Presentation standards, Installation and Information architecture and Persistence. Core framework-independent TypeScript, host-composed scoped server ports; isolated workers may be in-process coordination plus independently isolated execution or standalone worker. No compulsory separate network microservice. Declare compatible required and optional contracts and public resource contributions; no dependency on a source owner's internals.

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Clock and UUID Generator | trusted instant/durations; opaque IDs | required | authoritative validity/deadlines/identifiers; refuse affected commitments if unavailable; monotonic elapsed limits still stop work |
| Error Normalisation | schema-1 catalogue and safe projections | required | typed source errors; generic fail-safe projection if invalid, no raw fallback |
| IAM suite (host-supplied) | caller, authorisation, scope and qualified assurance | required | resource decisions and revocation; refuse if missing; no duplicate IAM or procedure engine |
| Policy / Workflow | independently qualified applicable procedure requirements and current exact-intent approval outcome | conditional mandatory where governed actions require qualification/procedure | refuse unknown applicability or missing/stale required completion; no IAM/Workflow duplication |
| Configuration | declarations and effective scoped revisions, approvals | required | validate applicable settings; refuse affected check/activation on invalid or missing revision |
| Audit | source evidence submission and independent receipt | required | gate sensitive actions, durable intent/reconciliation for committed effects |
| Logging | redacted diagnostics | required operational contract | record degradation independently; no rollback of committed effect |
| Message Queue | durable event transport/receipt | required | commit outbox first; delayed delivery and source reconciliation, no false delivery |
| Scheduler | durable due task initiation | required | recovery/expiry/retry initiation, durable due state remains owned; no silent missed tasks |
| Cryptographic | approved digest/integrity primitives | required | exact material and evidence binding; no weaker fallback |
| Legal Compliance / Privacy | qualified processing, applicable duties, holds and procedures | conditional required for applicable duties/rights/exceptional custody | unknown required authority prevents affected processing or exposure |
| Integrations | scoped external detector/transfer/receipt adapter | optional, required when approved external check selected | no outbound transfer without qualified binding; local checks continue, required external coverage unavailable |
| Storage / source ingress | scoped isolated material stream and grant; optional protected exceptional custody reference | required for reference input; direct bounded ephemeral stream also supported | verify expiry, scope and digest; inaccessible means incomplete; no general storage dependency for inline stream |
| Reporting, Observability, Caching | native contributions, safe health signals, optional cache | optional | native query/health remains; no cache-based clearance or bypass |
| Moderation, source owners, Federation | public scoped commands, events and evidence queries | cooperation, not reverse package imports | source enforcement and case decisions remain separate; no assumption of receipt |
| Theme Manager and UI | effective theme and reusable presentation components | required only when optional workspace enabled | core unaffected; do not render unsupported workspace |
| Help/i18n resource discovery | source-owned contributions | resource convention, optional help presentation | messages and essential correction remain usable independently |

Infrastructure: mandatory scoped application PostgreSQL 18 transactional store with distinct migration/runtime/diagnostic credentials, approved isolated scanner execution resources (CPU/memory/ephemeral disk/network), secure temporary ingress and qualified local malware engine for file mode; source-provided protected streams; scoped external egress only for enabled qualified adapters. No ownership of infrastructure provisioning. Use canonical infrastructure catalogue and selected environment contract; declared Desktop resources are not proof of readiness; no assumptions about uncatalogued production environments. Declare infrastructure requirements separately in implementation and require actual resource readiness. Content Security owns detector selection, qualification and execution semantics; the host supplies bounded isolated execution resources and any approved provider connection. An isolated worker running a qualified local scanning engine is a feasible deployment within the governed host and worker model; no new shared infrastructure service or particular vendor is required. At G2 reconcile each required port with its owner's published compatible contract and declare the selected resource requirements; at G3 and G4 demonstrate actual isolated execution, detector qualification and resource readiness. Missing or incompatible runtime bindings refuse affected operations. Do not invent infrastructure endpoints or accept a mock scanner operationally.

### Configuration

Declare settings under `content-security.` using Configuration's public setting declaration and effective revision contract. No independent settings database; store only immutable effective profile/provenance and qualification evidence. Platform approved floors and legal/source mandatory policies precede scoped additional restrictions; installation limits bound tenant/organisation options; personal/group preferences cannot lower safety or enable external processing. Installation controls providers and deployment; tenant/organisation administrators may tighten applicable profiles through scoped approval. Secrets supplied only as protected host/Integrations handles, never setting values readable by clients. Changes validate schema, known formats/categories, thresholds, bounds, applicable mandatory floors, provider qualifications and required approvals before activation; reject invalid revisions, keep last valid historical revision but refuse newly affected work if current required policy is unavailable/unknown. Material changes invalidate affected results; existing jobs record their original revision and must not offer current clearance under a newer incompatible policy.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| profiles | versioned non-empty profile set; default matrix §2 | installation + source/tenant/organisation additive; mandatory applicable checks cannot be lowered | configure + Configuration approval, validated activation |
| detector-qualifications | approved versioned qualification references; no external enabled by default | installation; local format/malware coverage required for corresponding file modes | configure + approval |
| permitted-transfers | purpose/category/recipient/region allowlist, default empty | installation and stricter tenant/source constraints | qualified Privacy/Legal and Configuration approval |
| thresholds | check/category/model-specific approved finite threshold and uncertainty band; no generic default | per qualified detector/profile; mandatory before probabilistic use | configure + independent quality evidence/approval |
| limits | typed positive bounded integer map, defaults and maxima §2 | installation caps; tenant/source may reduce, quotas aggregate across replicas | configure; larger resource profile needs explicit acceptance |
| deadlines | durations: inline 5s, check 30s, ordinary 120s, large 15m | bounded by §2 and inspection grant; no indefinite work | configure |
| retry | attempts 3, delays 5s/30s, bounded jitter | installation maximum; profiles may reduce | configure |
| validity | link 1h, other 24h maximum | shorten by policy/qualification | configure |
| retention | inspection 15m (approved large ≤60m), metadata 90d, delivery 30d, exceptional refs 30d, export 15m | lawful shorter/longer approved retention, no indefinite ordinary raw retention; holds separate | Privacy/Legal + Configuration |
| provider-budget | non-negative units and currency-qualified cost per tenant/installation per UTC day; default external 0 | external dispatch requires explicit approved positive budget and qualification | configure + budget authority; enforce reservation/reconcile |
| presentation | boolean false | deployment; optional workspace | host; require UI/theme and permissions when enabled |
| http-enabled | boolean false | deployment; protected adapter only | host; typed operations remain |
| maintenance | durations: expiry/cleanup 1m, reconciliation 5m, qualification/retention 1d | installation, no sweep replaces query-time validity; bounded pages | configure |

Initialise owner migrations under scoped migration identity, validate compatible schemas and configuration, port capability/health, approved detector intelligence, effective authority, trusted time and isolated resources; reconcile pending work and expose per-mode readiness. Missing mandatory prerequisite refuses affected operations; read-only historical results only where current authority and persistence remain valid, always labelled. On shutdown stop admissions, fence/finish work within deadline, release temporary grants/resources, preserve pending state/outbox and recover next start. Upgrade compatible additive contracts and schema, coordinate versioned providers and consumers, quiesce incompatible workers, migrate with rollback/recovery evidence and invalidate affected qualification. Do not downgrade required protection. Public compatibility preserves stable identifiers, error/event semantics and schema versions; incompatible versions require explicit migration and coordinated acceptance.

Host binds only scoped services, connections, approved configuration and application choices through one documented composition operation; optional adapter and workspace use public entry points, source enforcement stays in source capability, not repeated host scanner logic. Apply ADR-0012 applicable 50-line capability-specific integration budget. Publish implemented metadata and resource contributions at implementation; the target exports are specified in §8. No unresolved domain design decision is delegated to implementation; operational provider selection, qualification, lawful deployment-specific policy and G1 owner acceptance remain distinct prerequisites.

## 6. Presentation, help and internationalisation

Headless service is mandatory. Optional protected operator workspace under the default host-mounted `/admin/content-security` route; host owns navigation and can omit presentation entirely. Independently embeddable status component uses authorised public queries only, never raw content. Source-owner screens show safe pending, current named-check result, indicator, incomplete, stale, refused or unavailable status, next action and source's moderation/review route; no independent publish/ban/release action or duplicate Moderation workspace.

| Aspect | Requirement |
|---|---|
| Coverage and health — /admin/content-security | Coverage matrix, profile/version, modality/language, readiness, unsupported checks, queue/expiry/lag, usage and qualified provider health; getCoverage/getOperations/listQualifications; coverage.read/operate. Drill into affected scope, never imply zero threats on unavailable. |
| Assessments — /admin/content-security/assessments | Scoped searchable/filterable paginated list, state, exact revision, stage, timestamps, validity/completeness; getAssessment/listAssessments and listInvalidations. Detail shows named check outcomes and limitations, safe reason, correlation; read. Cancel/reassess/invalidate controls only under respective grants, with reason, confirmation and conflict refresh. Restricted detail via evidence.read with purpose, step-up and audit, no raw preview. |
| Profiles and detectors — /admin/content-security/profiles | Effective revision, scope, check applicability, threshold/qualification evidence, budgets and permitted transfer summaries. ValidateProfile then activateProfile using approved Configuration revision; qualifyDetector and isolateDetector only with required authority/approval. Show failed floor/coverage validation, pending procedure, effective revision, impacted coverage, isolation and review; no secret entry or unapproved override. |
| Operations and reports — /admin/content-security/operations | Queue/capacity/latency, incomplete work, due retry, failed delivery, deletion status, quality denominators, usage; getOperations/reconcileWork/getReport/exportAssessments/getExport. Scope/time filters and bounded pagination, export purpose/confirmation and protected download; report/export/operate permissions separately. Privacy receipt view only with privacy grant, through authorised Privacy workflow. |
| Embedded assessment status | Source-provided resource and authorised projection; pending progress and qualified current/stale status, accessible feedback; source controls resubmission or review, not direct evidence access. No raw detector details in contributor UI. |

Each screen supplies loading, empty, incomplete/stale, unavailable, permission denied, success and unsuccessful states; meaningful field labels, inline validation, safe retry/reconciliation, accessible confirmation and focus return. Keep selection scoped; clear cached view data on identity/tenant changes; no hidden inaccessible counts or prefetch. Apply WCAG 2.2 AA, keyboard/assistive technology, responsive layout, text status rather than colour alone, accessible updates without repeated focus theft, semantic Theme Manager tokens, shared UI, safe inert text rendering, locale-aware timestamps. Use host navigation and clear links back to source/Moderation through authorised public references.

Native `help/` contributions with stable IDs `content-security.admission`, `.outcomes`, `.challenge` (source contributors; safe limits and next action); `.assessment`, `.coverage`, `.profiles`, `.isolation`, `.operations`, `.privacy`, `.reports` (corresponding operator permissions; workflows, recovery, qualification, disclosure and receipts). Restricted detail remains server-side. Initial complete en-GB help and interface messages, stable keys and compatible resource versions; essential labels and recovery advice work without Help. Developer root contract explains all modes, grants, exact input/output, integration, check matrix/limits, uncertainty, events, lifecycle, troubleshooting and independent consumer steps.

Own `i18n/en-GB.json` and subsequent translations with keys `content-security.error.<defined suffix>`, `content-security.state.<job/validity/check/decision enum>`, `content-security.check.<check ID>`, `content-security.category.<declared category>`, `content-security.screen.<coverage|assessments|profiles|operations>.<label/action/state>`, `content-security.action.<operation>`, `content-security.feedback.<validation|confirmation|success|failure|pending|unavailable|stale|empty>` and all accessible labels. Message parameters limited to approved named counts, bounded durations, timestamps and safe identifiers; no source content or provider text. Use BCP 47 tags, host locale and approved fallback to source en-GB, CLDR/Intl formatting, direction and plural support. Missing keys fail resource validation; do not hard-code user text. Content translation is Not Applicable — source/Localisation owns original content and translations, and a translated variant needs its own assessment. Scanner language support is explicit, not inferred from interface locale. Contribute resources under ADR-0011 and ADR-0022; no per-message host registration or mandatory Help runtime dependency.

## 7. Acceptance criteria

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete owned service, §1–3 | All intended commands, queries, check catalogue, schemas, migrations, durable job/validity state, source events, error definitions, configuration declarations, scope and lifecycle implemented and mapped to root public contract; no source enforcement or private cross-owner access. |
| G2 | CS-01–16 and format matrix | Every required check and supported mode has qualified capability declarations, explicit unsupported/unknown behaviour and safe coverage; all approved floors preserved. No operational fake or placeholder detector. |
| G2 | Resources and presentation | Actual public metadata, infrastructure manifest, permissions, help/messages, optional adapter and screens match design; source errors conform to schema-1; prepared verification traces all requirements. |
| G3 | Admission/exposure, CS-02/09/13/14 | Independent source submits clean, malicious, malformed, archive/metadata/script, PDF/office, text, URL and imagery fixtures through real qualified local engines and applicable semantic providers. Named mandatory passes allow only exact-revision eligibility; unavailable/unsupported/inconclusive/flagged/stale checks never permit admission/exposure; no ordinary storage/preview before source gate. |
| G3 | Evidence quality, CS-01/03/05/07/16 | For each enabled format/category/language, representative benign and safely controlled hostile/evasion cases meet approved documented quality criteria; missing coverage and calibration visible; mutable URL expiry, policy/intelligence changes, corrections and restored records invalidate prior results, without altering history. |
| G3 | Authority, CS-04/10/11/12/15 | Guess IDs, tamper scope/grants, cross-account/group/tenant and replay remote claims, revoke during scan, attempt direct API/procedure bypass and weakening floors: no disclosure, transfer, reuse or unauthorised action. Private/E2EE not accessible remains qualified; authorised external transfer uses minimal purpose data and receipt; emergency isolate prevents affected clearance. |
| G3 | State and recovery, §2 | Real PostgreSQL restart, concurrent same/different idempotency keys, competing cancellation/completion, worker crash/lease expiry, deadline, lost provider response, audit/queue/config/time loss and duplicate/delayed events: one terminal commitment, no false success, durable recovery and bounded retry. Restore verifies holds/deletion, expiry and no replay of raw data. |
| G3 | Operational limits and privacy | Demonstrate §2 input/decompression/pixel/redirect/egress/queue budgets, rate and cost isolation and p95 workload targets on stated reference resources; no resource exhaustion across tenants or partial inspection marked clear. Verify actual grant disposal, retention, export, erasure/hold and independent provider deletion uncertainty with scoped real resources. |
| G3 | Public consumption and observability | Independent typed consumer uses root CONTRACT.md without source knowledge; all operation/error variants and event replay/sequence tested; safe status, reports, aggregates, logs, audit receipts and dependency failures match actual state. |
| G3 | Optional workspace | Enabled mode exercises real protected query/command journeys, qualification and isolation, list/filter, recheck, export, accessible feedback and scope changes; keyboard, screen reader, responsive layout and complete en-GB messages/help pass governing presentation checks. Disabled mode has no routes or UI dependencies and same service guarantees. |
| G4 | Integrated owner enforcement | Representative Publisher/Comments/Media or equivalent owners enforce before admission/exposure, recheck revision at commit, reconcile invalidations, keep source disposition distinct and support review by Moderation where selected. Direct API invocation cannot bypass source/IAM procedures. |
| G4 | Provider and composition acceptance | Actual approved scoped infrastructure and scanner resources, required ports and selected external integrations meet readiness, independent recovery and privacy/transfer conditions; host uses one documented composition operation and applicable 50-line budget; no mock-only acceptance or inherited remote clearance. |

No unresolved conceptual decision or ownership relationship remains within this specified detection boundary. Required capabilities, resource characteristics, trust boundaries, failure behaviour and acceptance conditions are defined independently of particular implementations. Owner acceptance is required for G1; compatible actual contracts, resource provision, qualified detectors and operational evidence are required at G2–G4 as applicable, not evidence of conceptual completeness.

## 8. Target callable and wire declarations

These definitions are the concrete target representation of §§1–7. They are server-only, structurally immutable at the boundary; arrays are read-only, inputs are copied/validated, and no opaque reference grants authority. `Id`, `Revision` and `Code` are bounded non-empty UTF-8 strings (1–128 characters); `Instant` is canonical UTC Clock interchange. A digest is exactly 64 lowercase hex characters for SHA-256; future algorithms require a versioned compatible definition. Numeric counts are non-negative safe integers; durations are integral milliseconds; finite scores are qualified by scale. No undocumented additional fields. `schemaVersion: 1` on serialised requests, replies and envelopes; typed calls use the same shapes without the transport wrapper. Optional fields are absent rather than null unless explicitly nullable.

~~~ts
export type Id = string
export type Revision = string
export type Code = string
export type Instant = string
export type Json = null | boolean | number | string | readonly Json[] |
  { readonly [key: string]: Json }
export type Partition = { installationId: Id; kind: 'installation' } |
  { installationId: Id; kind: 'tenant'; tenantId: Id; organisationId?: Id;
    groupId?: Id; accountId?: Id }
export type Ref = { owner: Id; type: Code; id: Id; scope: Partition; revision?: Revision }
export type Scope = { partition: Partition; owner: Id; resourceType: Code; resourceId: Id }
export type Digest = { algorithm: 'sha-256'; hex: string }
export type Part = { id: Id; format: Code; digest: Digest; bytes: number }
export type Material = { revision: Revision; digest: Digest; format: Code; bytes: number;
  language?: string; parts: readonly Part[] }
export type Stage = 'admission' | 'exposure'
export type Audience = 'private' | 'restricted' | 'public' | 'federated'
export type Intent = { scope: Scope; material: Material; stage: Stage; purpose: Code;
  audience: Audience; applicabilityRef: Ref; disclosureRef: Ref;
  idempotencyKey: Id; deadline: Instant; priorAssessmentId?: Id }
export type Grant = { reference: Ref; expiresAt: Instant; purpose: Code;
  recipient: Ref; transferConstraints: Ref }
export type Inspection = { kind: 'reference'; grant: Grant } |
  { kind: 'stream'; body: AsyncIterable<Uint8Array>; grant: Grant }
export type Context = { scope: Partition; actor: Ref; purpose: Code;
  correlationId: Id; deadline: Instant; procedureRef?: Ref }
export type Command = { idempotencyKey: Id; expectedRevision: Revision; reason: Code; procedureRef?: Ref }
export type NewCommand = { idempotencyKey: Id; reason: Code; procedureRef?: Ref }
export type JobState = 'accepted'|'running'|'retry-wait'|'completed'|'failed'|'cancelled'|'expired'
export type Validity = 'current'|'stale'|'revoked'|'superseded'
export type Decision = 'satisfied'|'indicator'|'incomplete'
export type CheckOutcome = 'clear'|'indicator'|'inconclusive'|'unsupported'|'not-accessible'|
  'not-run'|'not-applicable'|'error'
export type CheckId = 'format-integrity'|'malware'|'active-content'|'expansion-safety'|
  'metadata-risk'|'link-threat'|'text-threat'|'image-safety'|'harm-category'|
  'community-category'|'sensitive-disclosure'|'external-provenance'
export type Tier = 'B'|'F'|'R'|'O'
export type Finding = { check: CheckId; version: Revision; applicabilityReason: Code;
  outcome: CheckOutcome; category?: Code; severity?: Code;
  detector?: { id: Id; version: Revision; dataset?: Revision; model?: Revision };
  observedAt: Instant; validUntil?: Instant; coverage: readonly Code[];
  limitations: readonly Code[]; score?: { value: number; scale: Code; calibration: Ref };
  errorCode?: ErrorCode; evidenceRef?: Ref }
export type Job = { id: Id; scope: Scope; material: Material; stage: Stage;
  state: JobState; revision: Revision; acceptedAt: Instant; deadline: Instant;
  startedAt?: Instant; completedAt?: Instant; attempts: number; nextDue?: Instant;
  cancellationRequested: boolean; plannedChecks: number; finishedChecks: number;
  failureCode?: ErrorCode }
export type Assessment = { id: Id; jobId: Id; scope: Scope; material: Material;
  stage: Stage; profileRevision: Revision; findings: readonly Finding[];
  decision: Decision; indicator: boolean; complete: boolean; validity: Validity;
  acceptedAt: Instant; completedAt: Instant; effectiveAt: Instant; validUntil: Instant;
  invalidationSequence: number; revision: Revision; priorAssessmentId?: Id;
  correctionRef?: Ref }
export type Receipt = { jobId: Id; scope: Scope; state: JobState; revision: Revision;
  acceptedAt: Instant; deadline: Instant; statusRef: Ref }
export type Submission = { kind: 'accepted'; receipt: Receipt } |
  { kind: 'completed'; receipt: Receipt; assessment: Assessment }
export type AssessmentView = { job: Job; assessment?: Assessment;
  partialFindings: readonly Finding[]; checkedAt: Instant }
export type Summary = { jobId: Id; assessmentId?: Id; scope: Scope;
  materialRevision: Revision; stage: Stage; state: JobState; revision: Revision;
  acceptedAt: Instant; completedAt?: Instant; decision?: Decision;
  validity?: Validity; complete: boolean; validUntil?: Instant }
export type EligibilityInput = { scope: Scope; material: Material; stage: Stage;
  audience: Audience; applicabilityRef: Ref; assessmentId?: Id }
export type Eligibility = { scope: Scope; material: Material; stage: Stage;
  outcome: Decision; complete: boolean; indicator: boolean;
  validity: Validity | 'missing'; requiredChecks: readonly CheckId[];
  omittedChecks: readonly CheckId[]; reasons: readonly Code[]; checkedAt: Instant;
  assessmentId?: Id; evidenceRevision?: Revision; profileRevision?: Revision; validUntil?: Instant }
export type PageRequest = { cursor?: string; limit?: number }
export type Page<T> = { items: readonly T[]; nextCursor?: string; asOf: Instant }
export type Filter = PageRequest & { scope: Scope; state?: JobState; validity?: Validity;
  check?: CheckId; category?: Code; profile?: Id; detector?: Id;
  acceptedFrom?: Instant; acceptedTo?: Instant; completedFrom?: Instant;
  completedTo?: Instant; sort?: 'newest'|'oldest'|'state' }
export type InvalidationTarget = { kind: 'resource'; scope: Scope; materialRevision?: Revision } |
  { kind: 'assessment'; scope: Scope; assessmentId: Id } |
  { kind: 'qualification'|'profile'; scope: Scope; id: Id; version: Revision }
export type Invalidation = { id: Id; target: InvalidationTarget; sequence: number;
  reason: Code; effectiveAt: Instant; revision: Revision; replacementId?: Id }
export type InvalidationPage = { items: readonly Invalidation[]; nextCursor?: string;
  watermark: number; refreshRequired: boolean; asOf: Instant }
export type Correction = { id: Id; assessmentId: Id; reason: Code; reference: Ref;
  effectiveAt: Instant; replacementId?: Id; invalidation: Invalidation }
export type Limits = { textBytes: number; fileBytes: number; totalBytes: number;
  parts: number; links: number; archiveDepth: number; archiveEntries: number;
  expandedBytes: number; expansionRatio: number; imagePixels: number;
  mediaDurationMs: number; mediaBytes: number; redirects: number; networkObservationMs: number;
  inlineWaitMs: number; checkMs: number; ordinaryJobMs: number; largeJobMs: number;
  tenantRunning: number; tenantQueued: number; installationRunning: number;
  installationQueued: number; principalPerMinute: number; burst: number }
export type CheckDefinition = { id: CheckId; version: Revision; purpose: Code; tier: Tier;
  stages: readonly Stage[]; formats: readonly Code[]; languages: readonly string[];
  categories: readonly Code[]; applicabilityRules: readonly Ref[]; inputLimits: Partial<Limits>;
  evaluator: 'deterministic'|'probabilistic'; outcomes: readonly CheckOutcome[];
  disclosureClass: Code; maxValidityMs: number }
export type QualificationStatus = 'pending'|'active'|'isolated'|'retired'
export type QualificationProposal = { id: Id; version: Revision; mode: 'local'|'external';
  formats: readonly Code[]; languages: readonly string[]; categories: readonly Code[];
  checkVersions: readonly { id: CheckId; version: Revision }[];
  modelVersion?: Revision; datasetVersion?: Revision; licenceRef: Ref;
  qualityEvidence: Ref; calibrationRef?: Ref; securityEvidence: Ref;
  localityRef: Ref; retentionRef: Ref; deletionRef: Ref; permittedTransferRef?: Ref;
  exitRef: Ref; freshnessUntil: Instant; limits: Partial<Limits>;
  unit: Code; cost?: { amount: string; currency: string }; approvalRef: Ref }
export type Qualification = QualificationProposal & { status: QualificationStatus;
  revision: Revision; effectiveRevision: Revision }
export type ProfileProposal = { id: Id; revision: Revision; scope: Scope;
  formats: readonly Code[]; audiences: readonly Audience[]; purposes: readonly Code[];
  applicabilityRefs: readonly Ref[]; checks: readonly { id: CheckId; version: Revision;
    stages: readonly Stage[]; required: boolean; qualificationRef?: Ref; thresholdRef?: Ref }[];
  limits: Partial<Limits>; effectiveFrom: Instant; effectiveUntil?: Instant; policyRef: Ref }
export type Profile = ProfileProposal & { configurationRevision: Revision; approvalRef: Ref }
export type ProfileValidation = { valid: boolean; ready: boolean;
  issues: readonly { path: string; code: Code }[]; missingChecks: readonly CheckId[] }
export type Coverage = { profiles: readonly Profile[]; limits: Limits;
  matrix: readonly { check: CheckDefinition; required: boolean; supported: boolean;
    qualification?: { id: Id; version: Revision; validUntil: Instant }; reasons: readonly Code[] }[];
  readiness: 'ready'|'degraded'|'unavailable'; asOf: Instant }
export type Evidence = { assessmentId: Id; findings: readonly Finding[];
  provenance: readonly Ref[]; limitations: readonly Code[];
  custodyRefs: readonly Ref[]; auditReceipt: Ref }
export type Operations = { asOf: Instant; readiness: 'ready'|'degraded'|'unavailable';
  running: number; queued: number; oldestAgeMs?: number; availableCapacity: number;
  deliveryLagMs?: number; pendingReconciliation: number; usage: readonly Usage[];
  limitations: readonly Code[] }
export type Usage = { unit: Code; value: string; cost?: { amount: string; currency: string } }
export type ReconcileReceipt = { id: Id; items: readonly { id: Id;
  state: 'scheduled'|'already-pending'|'refused'|'unknown'; reason?: Code }[] }
export type ReportQuery = PageRequest & { scope: Scope; start: Instant; end: Instant;
  measures: readonly Code[]; dimensions: readonly Code[]; filters?: Filter }
export type ReportRow = { dimensions: Readonly<Record<Code, Code>>;
  measures: Readonly<Record<Code, { value: string | null; unit: Code;
    denominator?: number; suppressed?: boolean; limitations: readonly Code[] }>> }
export type Report = Page<ReportRow> & { generatedAt: Instant; watermark: number;
  coverage: readonly Code[]; missingData: readonly Code[]; lagMs?: number }
export type ExportReceipt = { id: Id; state: JobState; revision: Revision;
  expiresAt?: Instant; omissions: readonly Code[] }
export type Download = { mediaType: 'application/json'|'text/csv'; byteCount: number;
  expiresAt: Instant; body: AsyncIterable<Uint8Array> }
export type ExportView = { receipt: ExportReceipt; download?: Download }
export type PrivacyTarget = { scope: Partition; subject: Ref; purpose: Code; instructionRef: Ref }
export type Disposition = { id: Id; revision: Revision; deleted: number; retained: number;
  pending: number; unknown: number; receiptRefs: readonly Ref[]; retainedAuthority: readonly Ref[] }
export type Permission = `content-security.${'assess'|'read'|'cancel'|'invalidate'|'correct'|'evidence.read'|'coverage.read'|'operate'|'configure'|'isolate'|'report'|'export'|'privacy'}`
export type ErrorSuffix = 'invalid-input'|'invalid-format'|'invalid-scope'|'unauthenticated'|
  'forbidden'|'assurance-required'|'not-found'|'revision-conflict'|'idempotency-conflict'|
  'stale-evidence'|'unsupported-check'|'material-inaccessible'|'disclosure-denied'|
  'invalid-profile'|'qualification-invalid'|'procedure-incomplete'|'limit-exceeded'|
  'capacity-exhausted'|'budget-exhausted'|'authority-unavailable'|'configuration-unavailable'|
  'time-unavailable'|'persistence-unavailable'|'audit-unavailable'|'detector-unavailable'|
  'queue-unavailable'|'integration-unavailable'|'deadline-exceeded'|'provider-uncertain'|
  'disposition-uncertain'|'integrity-failed'|'security-isolated'|'internal'
export type ErrorCode = `content-security.${ErrorSuffix}` | 'unclassified'
export type Failure = { ok: false; error: { code: ErrorCode; messageKey: string;
  category: 'invalid'|'unauthenticated'|'forbidden'|'not_found'|'conflict'|'unavailable'|
    'throttled'|'internal'|'unclassified'; outcome: 'committed'|'not_committed'|'rejected'|
    'failed'|'cancelled'|'timed_out'|'uncertain'|'unknown'; retry: 'no'|'conditional'|'unknown';
  retryAfterMs?: number; correlationId: Id; operationRef?: Ref } }
export type Result<T> = { ok: true; value: T; correlationId: Id } | Failure

export interface ContentSecurityService<C = Context> {
  requestAssessment(c: C, x: { intent: Intent; inspection: Inspection; waitMs?: number }): Promise<Result<Submission>>
  getAssessment(c: C, x: { id: Id; scope: Scope }): Promise<Result<AssessmentView>>
  listAssessments(c: C, x: Filter): Promise<Result<Page<Summary>>>
  getEligibility(c: C, x: EligibilityInput): Promise<Result<Eligibility>>
  cancelAssessment(c: C, x: { id: Id; scope: Scope; command: Command }): Promise<Result<Job>>
  reassess(c: C, x: { priorId: Id; intent: Intent; inspection: Inspection; waitMs?: number }): Promise<Result<Submission>>
  invalidateEvidence(c: C, x: { target: InvalidationTarget; command: Command }): Promise<Result<Invalidation>>
  listInvalidations(c: C, x: PageRequest & { scope: Scope; afterSequence: number }): Promise<Result<InvalidationPage>>
  correctEvidence(c: C, x: { id: Id; scope: Scope; command: Command; evidenceRef: Ref; approvalRef: Ref }): Promise<Result<Correction>>
  getCoverage(c: C, x: { scope: Scope; format?: Code; audience?: Audience; stage?: Stage }): Promise<Result<Coverage>>
  getTechnicalEvidence(c: C, x: { id: Id; scope: Scope; purpose: Code; caseRef: Ref }): Promise<Result<Evidence>>
  listQualifications(c: C, x: PageRequest & { scope: Scope; status?: QualificationStatus; format?: Code }): Promise<Result<Page<Qualification>>>
  qualifyDetector(c: C, x: { scope: Scope; proposal: QualificationProposal; configurationRevision: Revision;
    command: NewCommand }): Promise<Result<Qualification>>
  isolateDetector(c: C, x: { scope: Scope; id: Id; command: Command }): Promise<Result<{
    qualification: Qualification; invalidation: Invalidation; coverage: Coverage }>>
  validateProfile(c: C, x: { proposal: ProfileProposal }): Promise<Result<ProfileValidation>>
  activateProfile(c: C, x: { scope: Scope; configurationRevision: Revision; procedureRef: Ref;
    command: NewCommand }): Promise<Result<Profile>>
  getOperations(c: C, x: { scope: Scope }): Promise<Result<Operations>>
  reconcileWork(c: C, x: { scope: Scope; jobIds: readonly Id[]; receiptIds: readonly Id[];
    command: NewCommand }): Promise<Result<ReconcileReceipt>>
  getReport(c: C, x: ReportQuery): Promise<Result<Report>>
  exportAssessments(c: C, x: { filter: Filter; purpose: Code; format: 'json'|'csv';
    command: NewCommand }): Promise<Result<ExportReceipt>>
  getExport(c: C, x: { scope: Scope; id: Id }): Promise<Result<ExportView>>
  exportPrivacyData(c: C, x: { target: PrivacyTarget; command: NewCommand }): Promise<Result<ExportReceipt>>
  disposePrivacyData(c: C, x: { target: PrivacyTarget; holdRef?: Ref; command: NewCommand }): Promise<Result<Disposition>>
  getDisposition(c: C, x: { scope: Partition; id: Id }): Promise<Result<Disposition>>
  getCatalogue(c: C, x: { scope: Scope; version: 1 }): Promise<Result<readonly CheckDefinition[]>>
}
~~~

All operations take the trusted context first, never a caller assertion accepted blindly. `getAssessment.id` accepts the assigned job ID or resulting assessment ID; both resolve only in the supplied scope. `correctEvidence`, `invalidateEvidence` and `cancelAssessment` use the actual current target revision; same key/fingerprint returns recorded effect, changed fingerprint rejects. `reassess` requires a matching prior identity and current material, and generates a new job. A successful result is only a qualified service outcome; a successful eligibility query can be incomplete or indicate danger. No expiry is supplied for missing evidence. Public ordinary findings omit restricted fields even when historically present; only `getTechnicalEvidence` can return separately qualified restricted references. `Evidence` never contains raw bytes. `Job` is the safe view; lease generation/provider secrets are not observable. A cancelled/expired/failed job can have partial findings, never a satisfied assessment. For conditional export download, distinguish query receipt from protected stream; a privacy export download requires the privacy grant in addition to scope/purpose checks, and does not grant general assessment export.

### Transport

The methods and paths in §3 are exact. POST requests serialize `{schemaVersion:1, input: ...}` with fields matching the typed input; path IDs are removed from input on the wire and reconstructed from the path. The only inspection variant allowed via HTTP is reference; authenticated server-to-server POST, no raw upload. GET parameters use the same field names, scalars as canonical strings, nested scope/filter values as JSON-encoded query values, never include a credential, actual URL, grant, raw material or restricted evidence in query strings. Reject duplicate, unrecognised or conflicting parameters. In all cases context comes from the trusted request, not the wire. Successful JSON responses are `{schemaVersion:1, ok:true, value, correlationId}`; status 202 for accepted pending effects, 200 for committed effects and queries. Export status returns JSON without body; GET same path with Accept application/json or text/csv requesting a ready download uses Content-Type, Content-Length, Cache-Control: no-store and stream expiry, after fresh authority checks (JSON export uses explicit `download=true` query to disambiguate). Never issue an unrestricted URL. Failure returns application/problem+json with RFC 9457 status/title/type, safe `code/messageKey/correlationId/outcome/retry` extensions and optional retry hint; no raw exception, sensitive detail or resource existence. Retry-After only for bounded positive retry hints. Unknown or uncertain results must not become HTTP 200 clearance. Schema version mismatch is invalid-input; 500 reserved for unexpected failures. Same rules for typed and HTTP adapters; direct API must not bypass procedures.

### Composition and supplied boundaries

The headless service is a server-only TypeScript runtime. The host supplies a pg-compatible pool for the owner schema, required trusted scoped providers, qualified execution resources, source authority and startup choices. Each registered source provides only its own source contribution; the host does not write a scanner adapter. ReportSource is a source contribution of Content Security, not a required live Reporting dependency. No source-specific business logic or provider credentials are embedded in the service public API. The following target owner ports are not new upstream provider protocols: map only verified published supplier operations (see reconciliation register). Providers lacking a complete compatible binding remain unavailable; no production substitute.

~~~ts
export type Pool = { connect(): Promise<{ query(text: string, values?: readonly unknown[]):
  Promise<{ rows: readonly Record<string, unknown>[]; rowCount?: number | null }>; release(): void }> }
export type Caller = { scope: Partition; principal: Ref; subjectId: Id | null;
  kind: 'person'|'service'|'guest'; service?: Ref;
  assurance: { level: 'aal1'|'aal2'|null; phishingResistant: boolean;
    authenticatedAt?: Instant; phishingResistantAt?: Instant; expiresAt: Instant; evidence: Ref } }
export type AuthorityDecision = { allowed: true; reason: Code; reference: Ref; validUntil: Instant } |
  { allowed: false; reason: Code; reference?: Ref; validUntil?: never }
export interface AuthorityPort<E> {
  resolveCaller(e: E): Promise<Caller | null>
  decide(caller: Caller, action: string, resource: { scope: Partition; owner: Id;
    type: Code; id?: Id; revision?: Revision; source?: Ref }): Promise<AuthorityDecision>
}
export type TimeReading = { instant: Instant; assuranceRef: Ref; validUntil: Instant;
  quality: 'qualified'|'unavailable' }
export interface ClockPort { now(): Promise<TimeReading>; monotonicMs(): number }
export type SourceRegistration = { owner: Id; scope: Partition;
  resourceTypes: readonly Code[]; materialFormats: readonly Code[];
  registrationRevision: Revision; authorityRef: Ref }
export interface SourceInspectionPort {
  open(c: Caller, input: { scope: Scope; material: Material; grant: Grant;
    deadline: Instant }): Promise<Result<{ body: AsyncIterable<Uint8Array>; grant: Grant }>>
  release(c: Caller, grant: Grant): Promise<Result<{ disposition: 'confirmed'|'unknown'; receipt?: Ref }>>
}
export interface DetectorExecutionPort {
  execute(input: { jobId: Id; attemptId: Id; qualification: Qualification;
    check: CheckDefinition; material: Material; body: AsyncIterable<Uint8Array>;
    deadline: Instant; limits: Limits; signal: AbortSignal }): Promise<Result<Finding>>
  dispose(attemptId: Id): Promise<Result<{ disposition: 'confirmed'|'unknown'; receipt?: Ref }>>
}
export interface ConfigurationPort {
  resolve(c: Caller, scope: Scope, keys: readonly string[]): Promise<Result<{
    revision: Revision; values: Readonly<Record<string, Json>>; approvalRef: Ref; validUntil: Instant }>>
}
export type ProcedureBinding = { source: Ref; operation: string; operationKey: Id; requestId: Id;
  target: Ref; targetRevision: Revision; intentDigest: string; profile: 'sha256-v1';
  participants: readonly Ref[]; requiredRoutes: readonly Ref[]; policyRevisions: readonly Ref[] }
export type ProcedureContext = { scope: Partition; actor: Ref; authority: Ref;
  purpose: Code; correlationId: Id; deadline: Instant }
export type ProcedureResult = {status:'verified';value:{case:Ref;binding:ProcedureBinding;
  disposition:'approved'|'rejected'|'pending'|'contested'|'withdrawn'|'invalid';
  qualification:'current'|'invalid'|'pending'|'unavailable';stageProofs:readonly Ref[];
  audit:readonly Ref[];effectiveAt:Instant};revision:Revision;observedAt:Instant;validUntil:Instant} |
  {status:'refused'|'unknown'|'unavailable';code:Code}
export interface WorkflowProcedurePort {
  getContentSecurityOutcome(c:ProcedureContext,x:{case:Ref;expectedBinding:ProcedureBinding}):
    Promise<ProcedureResult>
}
// Public Policy types as declared in its root CONTRACT.md; only this typed
// provider facet is selected. The source owns definition, exact operation facts and checks.
export type GovernedPolicyPort<C> = Pick<import('@nuxt-layers/policy').PolicyService<C>,
  'registerDefinitions'|'evaluatePolicy'|'qualifyEvaluation'>
export interface CustodyPort {
  submit(c: Caller, assertion: { eventId: Id; type: Code; scope: Scope; action: Code;
    target: Ref; at: Instant; correlationId: Id; purpose: Code; outcome: Code;
    approvalRef?: Ref }): Promise<Result<{ receipt: Ref; durability: 'committed'|'unconfirmed' }>>
  reconcile(c: Caller, input: { sourceEventId: Id; assertionFingerprint: Digest }):
    Promise<Result<{ receipt: Ref; durability: 'committed'|'unconfirmed' }>>
}
export type DiagnosticReceipt = { status:'pending'|'filtered'|'accepted'|'rejected'|
  'throttled'|'unavailable'|'uncertain'; durability:'unconfirmed'|'committed';
  eventId:Id; recordId?:Id; code?:Code; observedAt?:Instant; acceptedAt?:Instant;
  handoff:string; retry?:'no'|'conditional' }
export interface DiagnosticPort {
  record(input: { code: Code; eventId: Id; scope: Scope; operation: Code; occurredAt: Instant;
    correlationId: Id; durationMs?: number; state?: Code; error?: ErrorCode;
    detectorVersion?: Revision; count?: number }): DiagnosticReceipt
  getReceipt(eventId: Id): Promise<DiagnosticReceipt>
}
export interface ConstraintPort {
  qualify(c: Caller, input: { scope: Scope; subject: Ref; action: Code;
    purpose: Code; at: Instant; recipient?: Ref }): Promise<Result<{
    outcome: 'permitted'|'restricted'|'unknown'|'not-applicable'; reference: Ref;
    validUntil: Instant; restrictions: readonly Code[]; holds: readonly Ref[] }>>
}
export type EventPayload = {
  AssessmentAccepted: { jobId: Id; stage: Stage; deadline: Instant };
  AssessmentCompleted: { assessmentId: Id; decision: Decision; complete: boolean; indicator: boolean; validityRevision: Revision; validUntil: Instant };
  AssessmentInterrupted: { jobId: Id; state: 'failed'|'cancelled'|'expired'; reason: Code; uncertain: boolean };
  AssessmentInvalidated: { invalidation: Invalidation };
  ReassessmentRequired: { materialRevision: Revision; reason: Code };
  DetectorQualificationChanged: { id: Id; version: Revision; status: QualificationStatus; affectedCoverage: readonly CheckId[] };
  ProfileActivated: { profileId: Id; revision: Revision };
  EvidenceCorrected: { correctionId: Id; assessmentId: Id; replacementId?: Id; reason: Code };
  DispositionChanged: { disposition: Disposition };
}
export type EventName = keyof EventPayload
export type ContentSecurityEvent = { [K in EventName]: {
  eventId: Id; schemaVersion: 1; source: 'content-security'; type: K;
  scope: Scope; aggregate: Ref; sequence: number; revision: Revision;
  correlationId: Id; causationId?: Id; occurredAt: Instant; payload: EventPayload[K]
} }[EventName]
export type EventClaim = { event: ContentSecurityEvent; checkpoint: Id; commitmentEvidence: Ref }
export type EventReceipt = { outcome: 'accepted'|'duplicate'; eventId: Id; receipt: Ref } |
  { outcome: 'refused'|'unknown'; eventId: Id; code: Code }
export interface EventPort { accept(claim: EventClaim): Promise<EventReceipt> }
export type WorkResult = { outcome: 'completed'|'deferred'|'failed'|'unknown'; checkpoint?: Id }
export type WorkContext = { scope: Partition; occurrenceId: Id; deadline: Instant; signal: AbortSignal }
export type Task = { name: string; every: number; run(c: WorkContext): Promise<WorkResult> }
export type ExternalContext = {scope:Partition;actor:Ref;authority:Ref;purpose:Code;
  correlationId:Id;deadline:Instant}
export type ExternalResult<T> = {status:'verified';value:T;observedAt:Instant;validUntil:Instant;
  revision:Revision} | {status:'refused'|'unknown'|'unavailable';code:Code}
export type ExternalCapability = {operation:Code;schemaVersion:1;mappingRevision:Revision;
  providerVersion:Revision;categories:readonly Code[];formats:readonly Code[];
  dispositionOperation:Code;recipient:Ref;region:Code;maxBytes:number;validUntil:Instant}
export type ExternalSubmit = {connection:Ref;operation:Code;schemaVersion:1;mappingRevision:Revision;
  operationKey:Id;resource:Ref;material:Material;grant:Grant;qualification:Ref;
  checkId:string;checkVersion:Revision;purpose:Code;disclosureRef:Ref;deadline:Instant}
export type ExternalObservation = {checkId:string;checkVersion:Revision;providerVersion:Revision;
  observedAt:Instant;material:Material;classification:'no-match'|'indicator'|'inconclusive'|'unsupported'|'error';
  categories:readonly Code[];coverage:readonly Code[];limitations:readonly Code[];
  score?:{value:number;scale:Code;calibrationRef:Ref}}
export type ExternalAttempt = {attempt:Ref;state:'pending'|'confirmed'|'refused'|'unknown';
  material:Material;operationKey:Id;observation?:ExternalObservation;receipt?:Ref}
export type ExternalDisposition = {state:'confirmed'|'pending'|'unknown';attempt:Ref;
  operationKey:Id;receipt?:Ref}
export interface ExternalDetectorBinding {
  capabilities(c:ExternalContext,connection:Ref):Promise<ExternalResult<readonly ExternalCapability[]>>
  submit(c:ExternalContext,x:ExternalSubmit):Promise<ExternalResult<ExternalAttempt>>
  reconcile(c:ExternalContext,x:{attempt:Ref;operationKey:Id}):Promise<ExternalResult<ExternalAttempt>>
  dispose(c:ExternalContext,x:{attempt:Ref;instruction:Ref;operationKey:Id}):Promise<ExternalResult<ExternalDisposition>>
}
export interface ExternalProtectedRead {
  open(c:ExternalContext,x:{resource:Ref;material:Material;grant:Grant;deadline:Instant}):
    Promise<ExternalResult<{body:AsyncIterable<Uint8Array>;expiresAt:Instant}>>
  release(c:ExternalContext,grant:Grant):Promise<ExternalResult<{disposition:'confirmed'|'unknown';receipt?:Ref}>>
}
export interface ObservationPort {
  record(name: string, value: number, labels?: Readonly<Record<string,string>>):
    'queued'|'dropped'|'disabled'
}
export interface CatalogueCache {
  lookup(key: { scope: Partition; visibility: Code; revision: Revision; name: Code }):
    Promise<Result<{ value: Json; asOf: Instant } | null>>;
  store(key: { scope: Partition; visibility: Code; revision: Revision; name: Code },
    value: Json, ttlMs: number): Promise<Result<{ stored: boolean }>>;
  invalidate(scope: Partition, revision: Revision): Promise<Result<{ removed: boolean }>>;
}
export interface ContentSecurityHost<E> {
  pool: Pool; authority: AuthorityPort<E>; clock: ClockPort; configuration: ConfigurationPort;
  audit: CustodyPort; logging: DiagnosticPort; events: EventPort;
  detectors: DetectorExecutionPort;
  inspection: readonly { registration: SourceRegistration; port: SourceInspectionPort }[];
  policy?: GovernedPolicyPort<E>; workflow?: WorkflowProcedurePort;
  legal?: ConstraintPort; privacy?: ConstraintPort;
  integrations?: ExternalDetectorBinding;
  observability?: ObservationPort; cache?: CatalogueCache;
  httpEnabled?: boolean; presentationEnabled?: boolean;
}
export type Readiness = { state: 'ready'|'degraded'|'unavailable'; modes: readonly {
  mode: Code; ready: boolean; reasons: readonly Code[] }[] }
export interface ContentSecurityRuntime<E> {
  service: ContentSecurityService<E>;
  storageEligibility: StorageEligibilityFacet;
  commentAssessmentFor(context: E): Promise<Result<CommentAssessmentBinding>>;
  externalProtectedRead: ExternalProtectedRead;
  cooperation: Cooperation<E>;
  reportSource: import('@nuxt-layers/reporting/contracts').ReportSource;
  initialise(): Promise<Result<Readiness>>;
  readiness(): Promise<Result<Readiness>>;
  relay(): Promise<Result<{ accepted: number; pending: number }>>;
  tasks: readonly Task[];
  shutdown(deadline: Instant): Promise<Result<{ state: 'stopped'; pending: number }>>;
}
export declare function composeContentSecurity<E>(host: ContentSecurityHost<E>): ContentSecurityRuntime<E>
// In the optional Nuxt server entry only, using Nitro's public NitroApp type:
// composeContentSecurityNuxt<E>(host: ContentSecurityHost<E>, nitroApp: NitroApp): ContentSecurityRuntime<E>
~~~

UUID Generator, Error Normalisation and Cryptographic are ordinary declared framework-independent public library dependencies (no host wrapper that duplicates them). For exact bytes verify using Cryptographic's qualified digest API; never weaken or use digest as authority. The host supplies trusted authority/time inputs and approved cryptographic policy required by these providers. The external detector binding is the exact owner-published ContentSecurityDetectorV1.Service projection (the provider accepts a general string checkId; callers use only qualified CheckId values). ExternalProtectedRead is the selected approved source/Content Security contribution to that provider; it independently checks the registered source, recipient, current grant, exact immutable material, disclosure and deadline. Content Security validates qualified provider observations, maps only current named check coverage to a finding and independently applies the effective mandatory matrix. No external observation becomes automatic clearance. Use provider-owned attempt/key and confirmed deletion receipts; pending/unknown reconcile before retransmission. External mode is disabled unless current integration capability, approved detector, transfer authority and resource readiness qualify. The cache and observation ports likewise only project published provider contracts and never grant clearance. Reporting consumes owner-native qualified report contributions via the published ReportSource surface, not a synchronous runtime dependency. The detector port is the owned isolated execution boundary; it is not a host-selected safety verdict: Content Security qualifies approved engines, verifies findings, applies floors and owns retry, disclosure, integration, fencing, isolation and validity. A reference/stream grant may not give arbitrary storage or network access. For each external transfer validate the provider capability's recipient, region, exact operation/schema/mapping/provider versions, size, limits and supported disposition operation; an observation with unsupported version, unknown score scale, incomplete coverage, mismatched digest or absent required deletion capability cannot produce a clear mandatory finding. Local execution resources are always required; an external check additionally requires Integrations, explicit qualified legal/privacy authority and recipient transfer constraints. Optional cache, reports and telemetry use the published provider contracts described below; no requirement on their availability for core correctness.

Logging maps the approved source codes to the provider's exact registered DiagnosticDefinition/DiagnosticInput, source content-security, version 1, category operational-diagnostic, restricted classification and technical-operation purpose. Use source-bound actual scope, occurrenceTime and verified time evidence, operation name and correlation; approved current policy references, bounded count/duration and enumerated state/error/detector version only. Submit returns the qualified DiagnosticReceipt; pending/filtered or unconfirmed is not Logging custody, reconcile by eventId. Do not treat logging acknowledgement as evidence or roll back committed state on logging loss.

The runtime exposes exactly one composition operation; construction validates structure without admitting work. Initialise performs readiness checks and starts only eligible modes; invalid mandatory binding throws a safe invalid-input error at construction or returns qualified failure during initialisation. Shutdown prevents new acceptance, fences and preserves recoverable work. Scheduler registers returned tasks (milliseconds interval: due/expiry and grant cleanup 60,000; receipt reconciliation 300,000; qualification and retention 86,400,000, with bounded scoped batches). The owner drains its committed outbox through relay only, never via host database reads; Message Queue acceptance confirms custody, not source action. Due work and invalidation are owner-owned. Optional Nuxt entry exports the default layer declaration and `composeContentSecurityNuxt(host, nitroApp)` with identical runtime result, attaches lifecycle, registers the protected adapter only when enabled and workspace only when separately enabled. Presentation requires HTTP adapter selected with the same authority, UI and Theme Manager. No second compose call.

### Optional presentation

`ContentSecurityAssessmentStatus` is the independently embeddable component, registered through the Nuxt contribution (typed `#components` import). Props: `scope: Scope`, `assessmentId: Id`, `refreshKey?: string`; emits `updated` carrying the minimised `Summary`, `unavailable` carrying the safe `ErrorCode`, and `review-requested` with `{assessmentId, scope}` to the owning source. No slots containing raw evidence; default rendering is inert, accessible qualified status with refresh/loading, pending, incomplete, stale, unavailable and denied states. Source handles review/resubmission, not component. No direct browser use of service exports. The optional routes and actions are precisely those in §6, with all state changes through §3 operations and their permissions. Core deployment contributes help/message resource metadata but no routes, Vue dependency or UI state. Resources themselves are implementation deliverables, not claimed present.

### Registered source and governed procedure composition

SourceRegistration is a trusted declarative contribution, not a grant. The host supplies the selected source owners' public inspection contributions in the inspection array; Content Security owns dispatch/registration, rejects conflicting duplicates, validates source scope and never asks the host to implement a business adapter. The source owner provides its registered SourceInspectionPort implementation, bound to actual scoped immutable material and verified source identity. Content Security routes by the declared owner/resource/scope and never executes client callbacks. Validate the Grant.reference against one request identity, exact revision/digest/size/part manifest, recipient, purpose, transfer constraints and expiry. For accepted asynchronous work a grant must permit reopening the exact bytes or the service must already hold a verified complete bounded isolated temporary snapshot under that same grant. Direct stream must not be durably accepted with no authorised way to finish. A one-shot stream that cannot satisfy these conditions refuses without promising async success. Source revocation fences further reads immediately; release exactly once logically, reconcile uncertain or duplicate disposition, record separately from assessment. Registration absent, different owner, expired or unknown grant means refused/incomplete. Do not allocate a synthetic tenant/group. Receive the owner notices and emit the approved scoped events; source sequence is scoped by registered owner and partition. Source gates current evidence and independently enforces on exact revision at its commit. Lost notices require current query and reconciliation.

IAM's ContentSecurityAuthorityV1.Port supplies the exact Caller and AuthorityDecision. Revalidate current member standing, source scope, purpose, resource revision, decision reference and expiry; for designated high-risk human actions require aal2 and both authenticatedAt and phishingResistantAt within ten minutes (or stronger rule), unexpired assertion and decision. Non-human service uses scoped current authenticated identity and separately verified human approval where required; service or guest cannot acquire human assurance. No direct API bypass. Policy and Workflow are conditional when applicable: Content Security extracts exact registered source facts and obtains qualified current Policy evaluatePolicy/qualifyEvaluation, requiredProcedures and policy revisions. Where a procedure applies use existing Workflow case admission, then getContentSecurityOutcome with exact ProcedureBinding, target revision, canonical sha256-v1 intent, operation/key, participant and required route/policy revisions. Only verified current approved, each required route covered by current stage proof, required independent Audit receipt and unexpired qualification can satisfy. Re-evaluate policy and recheck source revision/authority immediately before effect. No proof from missing policy, stale case, client status, IAM allow or a timeout. Independently established not-required permits only the no-procedure branch; unknown applicability denies. Do not move approval into IAM or host code. No additional business route.

### Reconciliation, compatibility and independent acceptance

The intentionally preserved Storage facet in §9 is an additional view of core eligibility: publication, signed delivery and disclosure map to exposure, requiring current admission and applicable exposure evidence, independent source authority and the exact immutable Storage material. Its group/tenant/region properties cannot create cross-tenant access or require fictitious groups in core requests. For non-eligible results its historic required expiry is the checked instant or earlier, never positive validity. Return unknown when current qualified time is unavailable, with the input deadline as an upper bound, never eligible. Preserve the exact existing signature; expose it separately as `runtime.storageEligibility` with type `StorageEligibility.StorageEligibilityFacet` (types in namespace `StorageEligibility` to avoid replacing core type names). No runtime dependency of Storage on Content Security.

Test substitutes implement the same operations, closed results, scope, permission, retry, idempotency, terminal state, validity, invalidation sequencing and degradation. They may deterministically simulate detector and provider outcomes only in isolated verification; no substitute approves production material. Independently exercise all 25 operations, 9 event variants, all enumerated errors, 12 check families, both stages, missing/unsupported coverage, replay conflicts, destructive and disclosure actions, retained history, lease/expiry races, scope isolation, provider outages and every acceptance criterion in §7. No implementation, tests, builds or CI were executed for this documentation reconciliation.

### Settings and incoming cooperation types

The declarations below are the concrete value types for the settings table in §5; keys are prefixed `content-security.`, no arbitrary JSON configuration is accepted. Qualified references resolve in the applicable owner scope. No bearer secrets or provider endpoint fields.

~~~ts
export interface ContentSecuritySettings {
  profiles: readonly ProfileProposal[];
  'detector-qualifications': readonly Ref[];
  'permitted-transfers': readonly { purpose: Code; categories: readonly Code[];
    recipient: Ref; region: Code; approvalRef: Ref }[];
  thresholds: readonly { check: CheckId; category: Code; qualification: Ref; model: Revision;
    scale: Code; lower: number; upper: number; evidence: Ref }[];
  limits: Limits;
  deadlines: { inlineMs: number; checkMs: number; ordinaryMs: number; largeMs: number };
  retry: { attempts: number; delaysMs: readonly number[]; jitterMaxMs: number };
  validity: { linkMs: number; otherMs: number };
  retention: { inspectionMs: number; largeInspectionMs: number; metadataDays: number;
    deliveryDays: number; exceptionalReferenceDays: number; exportMs: number };
  'provider-budget': readonly { scope: Partition; unit: Code; dailyUnits: string;
    dailyCost: string; currency: string }[];
  presentation: boolean;
  'http-enabled': boolean;
  maintenance: { expiryMs: number; cleanupMs: number; reconciliationMs: number;
    qualificationMs: number; retentionMs: number };
}
export type SourceNotice = {
  schemaVersion: 1; eventId: Id; source: Ref; scope: Scope; sequence: number;
  correlationId: Id; occurredAt: Instant; reason: Code;
} & (
  { type: 'material-changed'|'material-deleted'|'permission-revoked'; materialRevision: Revision } |
  { type: 'configuration-activated'; configurationRevision: Revision } |
  { type: 'intelligence-updated'; qualificationId: Id; version: Revision } |
  { type: 'moderation-reassessment-requested'; assessmentId: Id; caseRef: Ref }
)
export interface Cooperation<E> {
  acceptNotice(context: E, notice: SourceNotice): Promise<Result<{
    outcome: 'accepted'|'duplicate'; eventId: Id; checkpoint: number }>>
}
~~~

The owner runtime supplies `cooperation: Cooperation<E>` for authenticated, explicitly registered source deliveries; input event is mapped from its owner-published public version, not arbitrary external JSON. Match producer, purpose, scope, sequence, exact revision and current facts before durable acceptance. Duplicate identical notice returns checkpoint; conflicting event/sequence rejects; gap triggers reconciliation and blocks current affected eligibility pending qualified facts. Moderation requests do not reuse bytes or automatically create new assessment without source grant. Source grant release/disposition uncertainty is included in the operation history; no missing callback grants permission.

The default settings in §5 and §2 are normative, with no external transfer and zero external provider budget unless approved. Typed thresholds are finite ordered lower/upper uncertainty boundaries in the declared calibrated scale, not global safety probabilities; reject missing quality evidence. Duration, count and size settings must be positive bounded integers except budget zero; no generic threshold or jitter default is asserted, bounded jitter is part of the approved retry policy and cannot exceed the deadline. Exact applicable check catalogue activates only after qualification. Tenant values can only add restrictions within installation limits.

### Supplier binding register

Versions below are interface compatibility identifiers, not released package versions or proof of operational acceptance. Provider names refer to their root public contracts listed in Resources. Project only qualified supplier results into §8 owner ports; do not require circular package imports. Mandatory means mandatory for the applicable mode; optional absence modes are in §5. All inputs belong to their authoritative owner; verify exact current trusted scope, purpose, revision, recipient and permissions at each exchange. Provider failure is never positive evidence.

| Provider / compatibility | Public binding and failure qualification |
|---|---|
| Clock 1 | createRequiredClock(provider) / now(); separately verify infrastructure time assurance; monotonic duration is host resource, not Clock time. Invalid/stale readings block effects. |
| UUIDGenerator 1 | generateUuid(v4|v7), exact existing UUID binding in §9. |
| ErrorNormalisation 1 | normaliseError(request) schema 1 and formatStandardError; declare exact owner codes, category/severity/outcome. No raw exception fall-through. |
| IAMIntegration 1 | ScopedTechnicalIAM.resolveCaller / resolveContext / decide; trusted actual installation/tenant/group; verify exact action, revision, evidence, expiry and assurance. ContentSecurityAuthorityV1.Port published; qualified exact caller/decision and recency, source scope and explicit refusal. Procedure is independently qualified by Policy and Workflow. |
| Configuration 2 | ResourceSettings.resolveEffective(caller,{context,keys,atomicRequired:true}), registerResourceContext, qualified revision and approvals; partial, invalid, stale are unavailable; no local settings authority. |
| Audit 1 | Audit.submit(event, assertion), reconcileReceipt(event,{sourceEventId,assertionFingerprint}); register each versioned source code; only verified committed receipt clears pre-effect gate; keep durable intent otherwise. |
| Logging 1 | LoggingService.submit(DiagnosticInput), submitDurable/getReceipt where needed; pending/filtered not accepted. Content Security version-1 producer codes and policy-bound DiagnosticDefinition/DiagnosticInput mapping published by Logging; map warning to warn, critical to fatal; degradation never reverses commitment. |
| MessageQueue 1 | handoff(context, MqClaim, MqSourceClaimPort); verifyCommitted/checkpoint and acceptDelivery; positive accepted/duplicate receipt with stable event ID confirms custody, not source disposition; checkpoint unknown reconciles. Scope and classification validated independently. |
| Scheduler 1 | Task / Contribution (owner, tasks, bindings, resolveTaskCaller, classifyTaskResult, scope, snapshotRevision) plus registerSchedule. Owner tasks registered using exact published scheduler types and qualified invocation; no host business relay; unknown completion is unknown. |
| Cryptographic 1 | generateDigest({ ...Request, content }) and verifyDigest({ ...Request, content, expected }); qualified profile, exact stream length, SHA-256 minimum; verify digest bytes; unsupported/refused/uncertain denies. No private cipher or weaker substitute. |
| Policy 1 | evaluatePolicy/qualifyEvaluation, registerDefinitions; current exact operation binding, requirement and revisions, no missing coverage waiver. Conditional governed action. |
| Workflow 1 | ContentSecurityProcedureV1.Service.getContentSecurityOutcome; qualified current approved, exact intent and routes with stage/Audit proof; unknown or absent refuses. Conditional procedure-gated action. |
| LegalCompliance 1 | getQualifiedConstraints with ConstraintQuery/QualifiedConstraint; current effective interval, restrictions, holds and complete coverage. Unknown is never not-applicable. Applicable legal conditions fail closed. |
| Privacy 1 | resolveProcessing, resolveDisclosure, resolveRetention; same purpose, exact resource, actor, category, qualified recipient/region and hold; no use beyond authorised actions, retention is not disclosure. Owner receives lawful disposition instructions and reports qualified copy status. |
| Integrations 1 | ContentSecurityDetectorV1.Service and ProtectedRead exact shapes published; scoped capability, submit, reconcile and dispose over registered provider-operation, receipt/deletion; unknown or unverified result never permits affected check. |
| StorageService 2 | storageFor('content-security').get(context,{ref}) / head; protected scoped read only, no public URL, source grant separately checked; preserve exact length/digest/type/revision. Source-owned admission and expiry; no reverse import. Source grant open/release and disposition defined by registered owner contribution; no reverse import. |
| Reporting 1 | ReportSource declaration/readSnapshot/readBatch/verifyCurrent; native aggregates with explicit suppression, scope and watermark. No runtime dependency on Reporting for queries. |
| Observability 1 | Recorder.record/flush: declared measures, safe labels, queued/dropped/disabled not proof; native readiness unaffected. |
| Caching 1 | CacheHandle.lookup/store/invalidate scoped declared namespace; never cache eligibility, authority or raw evidence; only non-sensitive derived values per §3. |
| SemanticPresentationTheme 1 | Effective theme token vocabulary/useThemeRuntime; current public one-call composition is blocked; optional workspace not accepted until provider supported. No Theme Manager changes. |
| UI 1 | Documented #components UiBadge, UiAlert, UiButton, UiTable, etc.; shared accessible tokens; current development subset only; optional workspace requires accepted compatible UI and theme. |

Source owners (Publisher, Comments Engine, Media, Course, Marketplace, Reviews, Federation, Mailer and other eligible callers) own grants and immutable material, authority and enforcement. They invoke requestAssessment, getEligibility and listInvalidations, and receive scoped event facts; Moderation independently retrieves restricted evidence or requests reassessment, never changes a finding. Federation independently verifies remote provenance and does local mandatory checks. Neither side imports the other's internals or waits on source action to answer eligibility. The authoritative design and corresponding source contract facets establish the common grant/disposal and event input binding. Reviews lacks a published owner contract; its approved conceptual design establishes the same exact interaction for independent consumption and must be reflected in its pending owner contract before runtime integration. Content Editor only displays qualified source-owned outcomes and is not a direct dependency. Do not infer operational compatibility from a published target.

**Reconciliation status.** The scoped target supplier interfaces are specified at their owners and reflected here; existing target and legacy implementation states remain distinct. No accepted production service or qualified detector is inferred. Theme Manager remains untouched: the optional workspace consumes its published effective semantic vocabulary, is disabled by default and cannot activate until the selected provider composition is operationally accepted. This is a deployment readiness condition, not a requirement to change Theme Manager or weaken the headless contract. Neither Reviews' unpublished full contract nor separate editor contract is required to implement Content Security or isolated source substitutes; subsequent owner contract adoption must preserve these interfaces. All selected-mode integrations require compatible implementation acceptance at G2–G4.

## 9. Preserved Storage, UUID and Comments Engine compatibility facets

This bounded coordination contract derives from the approved Content Security conceptual design (Resources). Compatibility 1 target; preserved compatibility facet, not a release or implementation claim. No new provider protocol or browser grant.

```ts
export namespace StorageEligibility {
export type Scope = {installationId:string;tenantId:string;groupId:string;consumer:string;dataRegion:string}
export type Material = {owner:string;type:string;id:string;revision:string;sha256:string;size:number;contentType:string}
export type EligibilityContext = {scope:Scope;actorRef:string;decisionRef:string;purpose:string;correlationId:string;deadline:string}
export type Stage = 'storage-publication'|'storage-signed-delivery'|'storage-disclosure'
export type EligibilityResult = {outcome:'eligible'|'ineligible'|'unknown'; material:Material;scope:Scope;
 stage:Stage;decisionRef:string;policyRevision:string;validUntil:string;assessmentRef?:string}
export interface StorageEligibilityFacet {
 getEligibility(c:EligibilityContext,input:{material:Material;stage:Stage;assessmentRef?:string}):Promise<EligibilityResult>
}
}
export type StorageEligibilityFacet = StorageEligibility.StorageEligibilityFacet
```

This is a bounded projection of approved getEligibility, not permission to inspect or disclose. Trusted server context, source registration and exact immutable material required. Eligible only for current completed required checks bound to source/revision/digest, stage, scope, current policy and validity; missing, stale, omitted mandatory check, indicator, incomplete or unavailable returns unknown/ineligible, never pass. Content Security owns assessment, invalidation and technical eligibility; source owns use and publication authority, obtains the verdict independently then issues Files eligibility referencing source decision and qualified assessment. Storage verifies exact digest/size/type, revision, stage and current provenance, not scanner implementation. Protected staging for assessment may occur under independent admission/write authority and is not public custody. No Storage-to-Content Security runtime dependency; no cyclic custody, raw scanner output, secret URL or content in decision. The complete owner target is specified in §§1–8.

### UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers in the approved operating scope. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

### Comments Engine text assessment binding (target version 1)

Compatibility 1, target server-only projection for Comments Engine. This is additive to existing public interfaces and is not implementation or acceptance evidence. It is a reusable owner-supplied binding of the named conceptual operations, not a new browser endpoint, host business adapter or reverse dependency. No private imports.
 
```ts
export namespace CommentAssessment {
export type Id = string
export type Token = string
export type Instant = string
export type Scope = { installationId: Id; ownership: 'installation' } |
  { installationId: Id; ownership: 'group'; tenantId: Id; groupId: Id }
export type Resolution<T> = {status:'qualified';value:T;validUntil:Instant} |
  {status:'absent'|'denied'|'unknown'}
}
```

UUIDs canonical RFC 9562; tokens non-empty and at most 256 UTF-8 bytes; times UTC ISO 8601. Closed version-1 objects; reject malformed, unknown fields and mismatched scope. Caller/workload, permissions, current standing and assurance come from verified server context bound at composition, never a supplied ID or token. A qualified response expires at the earliest source, policy, evidence or authority expiry. Absent/denied/unknown never grants permission; conceal inaccessible existence. Bounded requests and deadlines; unknown commitment requires lookup/reconciliation of the original operation, never new-key retry. Independent test doubles reproduce permission, scope, expiry, invalidation, failure and uncertain outcomes; no production substitute.

The approved service design (section 3 requestAssessment, getEligibility, listInvalidations) owns technical findings; Comments Engine owns immutable text revision, its release and local moderation. Expose the `assessment-request`/assessment-query projection below from the composed Content Security service, bound once to the registered source workload. Use the existing source material-grant model; no raw unauthorised input, store or browser upload.

```ts
import type { RichTextNode } from '@nuxt-layers/rich-text'
export namespace CommentAssessment {
export type SafeBody = {format:'plain';body:string}|{format:'inline';body:RichTextNode[]}
export type Assessment = { revisionId:Id; assessmentRef:Token; verdict:'clear'|'adverse'|'unknown';
 providerVersion:Token; checkVersion:Token; expiresAt:Instant; provenance:Token }
export type CommentAssessmentInput = {revisionId:Id;scope:Scope;content:SafeBody;
 profile:Token;operationId:Id}
export interface CommentAssessmentBinding {
 assess(input:CommentAssessmentInput):Promise<Resolution<Assessment>>
}
}
export type CommentAssessmentBinding = CommentAssessment.CommentAssessmentBinding
```

The binding validates exact canonical validated text or safe Inline tree, the registered immutable source revision, digest, size, profile, purpose, stage (pre-publication/revision release), and source disclosure grant before requesting assessment. Source text ≤8,000 Unicode scalars and 64 KiB encoded input; reject unsupported format or policy, no attachment/HTML or external fetch. Provider computes/verifies canonical material digest and scopes operationId to source and scope. Same key and intent recalls the original assessment; changed intent conflicts (denied), no duplicate work. Resolve the same ID via getAssessment/getEligibility on repeat; accepted or interrupted work yields unknown until terminal, current evidence exists. Map eligible/current complete required checks to clear; confirmed adverse/ineligible to adverse only with attributable current finding; pending, detector outage, stale, unqualified, incomplete or omitted required checks to unknown. Output references provider/check versions, exact revision and expiry; no detector details or body. For release, assess again against current effective profile, getEligibility and invalidations; do not use a historical clear. At-least-once invalidation requires recheck; source may retain pending or restricted state; never automatically publish. An assessment is not legal clearance, case disposition or source permission. Existing Storage-facing projection is unchanged.


The owner runtime exposes commentAssessmentFor(trusted source Context) to obtain the original source-bound assess(input) signature; no host implements the assessment or bypasses the source grant. Preserve RichTextNode as a compile-time-only reference to Rich Text's public types, not an additional runtime service. If admission and exposure are both required, clear is impossible until both current qualified gates are satisfied. No direct content persistence or invented pre-publication check.


## Process source cooperation facet (target compatibility 1)

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

The following projection is supplied by the owner through its composed service, retaining the native target's operations and behaviour.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export type ProcessMaterial = { file: ProcessSourceRef; digest: string; bytes: number; mediaType: string; source: ProcessSourceRef }
export interface ProcessContentSecurityFacet<E> {
  requestProcessAssessment(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { material: ProcessMaterial }): Promise<ProcessBindingReceipt<ProcessSourceRef>>
  getProcessEligibility(c: ProcessBindingCall<E>, i: { material: ProcessMaterial; assessment?: ProcessSourceRef; stage: 'evidence-acceptance'|'protected-delivery' }): Promise<ProcessQualification<{ outcome: 'eligible'|'ineligible'|'unknown'; assessment: ProcessSourceRef; digest: string }>>
}
```

Map to Content Security assessment admission and current getEligibility with exact material immutable bytes/digest/revision, actual source scope and policy. Interpret evidence-acceptance and protected-delivery through the provider's registered admission/exposure stages, only if current complete evidence covers exact intended use. Incomplete, unknown, indicator, failed detector, stale/expired or mismatched evidence never becomes eligible. No scan or file custody in Process; do not infer safety from a Storage receipt. Verify current again before protected use and respect revocation.
