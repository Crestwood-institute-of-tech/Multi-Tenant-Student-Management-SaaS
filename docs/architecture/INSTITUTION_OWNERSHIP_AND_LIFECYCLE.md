# Institution Ownership and Lifecycle Architecture

**Status:** Recommended architecture pending explicit project-owner approval.
The project owner selected a dedicated `owner` membership role distinct from
`institution_admin`; the role and workflows are not implemented. Decision
statuses remain Proposed until approved. Do not treat these recommendations
as deployed controls.

## 1. Current implementation boundary

The current code defines:

- `Institution.Status`: `draft`, `active`, `suspended`, `closed`.
- `Membership.Role`: `institution_admin`, `academic_staff`,
  `finance_staff`, `student`, `guardian`.
- `Membership.Status`: `active`, `suspended`, `removed`.
- One unique Membership per `(institution, user)`, with one `role` field.
- Tenant resolution that admits `draft` and `active` institutions, and returns
  404 for `suspended` and `closed`; active membership is required.
- A default-deny role permission that uses the role on the resolved
  institution's current active membership.
- Django session authentication. Neither authentication nor the tenant
  context currently establishes ownership.

There is no owner role, ownership field, owner service, institution creation or
lifecycle API, audit-event store, or final-owner enforcement. The versioned
API accepts, lists, and retrieves institution provisioning requests, but does
not verify, approve, or provision them. Model-level validation alone is not
protection against bulk updates or direct database writes. The selected
owner-role direction requires a future schema migration.

## 2. Institution provisioning and initial owner assignment

### Current implementation boundary

The current custom User has a unique email and Django's active-account flag;
login rejects inactive accounts. There is no email-verification state,
verification or approval workflow, platform-provisioning authority,
owner-acceptance flow, or provisioning audit trail. A limited authenticated
request API supports intake and requester-owned reads only; it performs no
eligibility or verification checks and grants no permissions. The
recommendations below require additional functionality and must not be
interpreted as current checks or permissions. Do not provision institutions
until the project owner approves creator eligibility, verification, approval
authority, and audit requirements, and the required controls exist.

The persistence foundation records a requested institution name and canonical
slug, requesting account, proposed initial owner, pending status, and timestamps.
Authenticated users can submit requests and read only their own request history
and details; history uses 20-item page-number pagination. Request submission
does not make eligibility decisions or create an Institution or Membership.
It intentionally does not enforce request uniqueness or idempotency;
duplicate-claim handling, request outcomes, and any terminal states remain
product-policy dependencies.

### Recommended workflow

Treat these as separate, attributable milestones, not synonyms:

1. **Request:** An authenticated, active account submits a provisioning
   request. Authentication and active account status are the minimum technical
   prerequisites; whether additional creator eligibility criteria apply is a
   product-owner decision. The creator may nominate themself or another
   person as proposed owner, but the request grants neither person membership
   or tenant authority.
2. **Verification:** A future, explicitly authorized verification function
   determines whether the institution exists and whether the creator is
   eligible to request it under the product-owner-approved policy. Identity,
   institutional authority, acceptable evidence, alternative evidence,
   exceptions, and who can attest to verification are not defined by this
   architecture. The verifier records a decision and non-sensitive evidence
   references, not an invented evidence checklist. A disputed or inconclusive
   case remains pending or is rejected under the approved process; it does not
   advance by default.
3. **Initial-owner acceptance:** Identify one proposed owner by account and
   obtain that person's explicit,
   institution-specific acceptance of the `owner` role before provisioning.
   Acceptance must be attributable to the proposed owner and distinct from
   the creator's request, including when both are the same person. A future
   single-use challenge should be bound to the institution/request and stored
   only as a digest; its delivery channel, identity-proofing method, and
   expiry are product/security decisions, not defined here. At assignment the
   owner must have an active account to satisfy the final-owner invariant.
   Do not assign a role supplied by the client.
4. **Approval:** A platform approval function, if approved by the project
   owner, reviews the completed verification, proposed-owner acceptance, and
   conflicts, then records an explicit provisioning decision. Recommend that
   the approver be a separately authorized actor who is not the creator or
   proposed owner. Whether verification and approval require different
   people, whether exceptions need additional review, and which platform
   actors may perform either function require explicit product-owner
   decisions. No platform role, staff permission, support interface, or
   approval capability currently exists. Do not infer this authority from
   institution membership, Django `is_staff`, or `is_superuser`.
5. **Provisioning:** Only after successful verification, owner acceptance,
   and approval, create the Institution with status `draft` and its initial
   active owner Membership in one transaction. Derive the owner from the
   accepted request; reject client-selected roles. In that transaction,
   revalidate the approval, request-bound acceptance, and proposed owner's
   active-account status. If a precondition no longer holds, do not create
   either row; record an attributed transition back to review, which may
   request applicant action. Insert the successful provisioning and
   initial-assignment audit events and mark the request provisioned in the
   same transaction. If any write, including audit
   insertion, fails, roll back the Institution, Membership, and success
   events. Record a failure separately only after rollback succeeds; never
   represent a failed transaction as successful or leave a non-closed
   institution without its initial available owner.
6. **Activation:** Provisioning approval does not activate the institution.
   After required setup is complete, the active owner separately requests
   activation and an independent platform approver approves it under the
   lifecycle rules in section 5. Keep the existing status vocabulary:
   verification/request states belong to the separate provisioning workflow,
   not a new Institution status. A `draft` context remains governed by the
   existing resolver but does not authorize business APIs.

### Proposed request state and transition contract

The following is a workflow recommendation for a future implementation, not an
accepted product decision or a description of the current model. The current
`InstitutionProvisioningRequest.Status` contains only `pending`; no review
state machine, verifier, approver, or owner-acceptance mechanism exists.
Workflow states belong to the request, never to `Institution.status`.

| Proposed request state | Meaning |
|---|---|
| `submitted` | Request was recorded and awaits authorized review. |
| `in_review` | An authorized reviewer is evaluating the request, evidence, and conflicts. |
| `awaiting_applicant` | The requester must provide information or correct request details. |
| `awaiting_owner_acceptance` | After successful initial verification, the proposed owner must explicitly accept this request's initial-owner assignment. |
| `ready_for_decision` | Review findings are complete, required conflicts are dispositioned, and the request awaits a distinct final decision. A positive decision additionally requires successful verification and owner acceptance. |
| `approved` | Provisioning was approved; the institution and membership do not yet exist. |
| `provisioned` | The approved request, draft institution, active owner membership, and success audit committed atomically; terminal success. |
| `rejected` | An authorized final decision-maker recorded a reasoned negative decision; terminal. |
| `withdrawn` | The requester withdrew the request before provisioning; terminal. |
| `expired` | An approved policy deadline elapsed while action was required; terminal. |

Proposed permitted transitions:

| From | To | Condition and actor |
|---|---|---|
| `submitted` | `in_review` | An explicitly authorized reviewer accepts the case for review. |
| `in_review` | `awaiting_applicant` | Reviewer records the information needed and a response deadline set under approved policy. |
| `in_review` | `awaiting_owner_acceptance` | Successful initial verification is recorded; reviewer initiates request-bound owner acceptance. No tenant authority is granted. |
| `in_review` | `ready_for_decision` | Review findings and conflicts are resolved or dispositioned. Approval is possible only if verification and owner-acceptance gates succeeded. |
| `awaiting_applicant` | `in_review` | Requester responds or supplies permitted corrections; reviewer rechecks the case. |
| `awaiting_owner_acceptance` | `in_review` | Proposed owner accepts; reviewer records the outcome and rechecks the case. |
| `awaiting_owner_acceptance` | `awaiting_applicant` | Proposed owner declines and the requester may nominate a replacement, subject to approved policy. |
| `awaiting_owner_acceptance` | `ready_for_decision` | Proposed owner declines and review is complete for a negative decision; approval is not permitted. |
| `ready_for_decision` | `approved` | A separately authorized final approver records an affirmative decision after all positive gates succeed. |
| `ready_for_decision` | `in_review` | Approver identifies a missing check or new conflict and records why review must resume. |
| `ready_for_decision` | `rejected` | Authorized final approver records a reasoned negative decision. |
| `approved` | `provisioned` | One transaction creates the draft institution and active owner membership, records the provisioned state, and writes success audit events. |
| `approved` | `in_review` | Before provisioning, an authorized approver records new evidence, a conflict, an inactive proposed owner, or invalidated acceptance; preserve the prior approval event. |

In addition, the requester may move any unprovisioned, nonterminal request to
`withdrawn`. An approved deadline may move a request awaiting applicant or
owner action to `expired`; apply expiry only after its deadline and notification
rules are approved. An authorized final decision-maker may reject a request
once review findings are complete and records a reason. `rejected`, `withdrawn`,
and `expired` requests do not reopen: a later attempt gets a new request ID
and repeats review, with a privacy-safe link to prior requests only if
retention and resubmission policy permit it. `provisioned` is terminal success,
not an invitation to submit a second request for the same institution;
subsequent changes follow institution lifecycle and owner-succession rules.
Provisioning is the point of no return for request withdrawal.

Verification outcome, owner acceptance, conflict findings, and approval
attribution are durable decision facts and audit events, not substitutes for
the request state. Recommend requesting owner acceptance only after successful
initial verification, to avoid involving a proposed owner in an unverified
claim. A `verified` result permits the reviewer to request owner acceptance.
An `inconclusive` result remains in review or moves to `awaiting_applicant` if
specific information is needed; it cannot support approval. A `not_verified`
result proceeds to a negative final decision without requesting acceptance.
`ready_for_decision` requires a documented resolution or disposition of every
flagged conflict; affirmative approval also requires successful verification
and owner acceptance. Approval is not activation: an
`approved` request has no Institution or Membership until provisioning
commits, and a provisioned Institution remains `draft`.

### Proposed review, evidence, and separation of duties

Create no implicit platform authority from membership, `is_staff`, or
`is_superuser`. Recommend a future, narrowly scoped provisioning-review
capability with explicit server-side authorization, least privilege,
revalidation on every operation, and audited access to evidence. Who may grant
that capability, whether reviewers are employees or contracted operators, and
how emergency access is governed require project-owner decisions. Reviewers
should assess the approved identity, representative-authority, and institution
verification criteria; document conflicts; request additional information;
record verification outcomes; and prepare a review recommendation. They do
not create tenants or assign roles by editing request data.

Recommend that neither requester nor proposed owner can act as reviewer,
verifier, or final approver for their own request. Further recommend that the
final approver be a different person from the verifier, with the approver
independently checking the evidence references, verification result, owner
acceptance, conflict disposition, and policy exceptions. This two-person rule
is a proposed separation-of-duties control, not an implemented role or
approved staffing policy. Define any narrowly scoped exception, escalation,
or emergency path before implementation; never infer it from existing staff
or administrator status.

Verification outcomes should distinguish `verified`, `not_verified`, and
`inconclusive` (more information or review is required). Record which
approved criteria were evaluated, findings, verifier, time, and non-sensitive
evidence references. Do not prescribe evidence types, providers, thresholds,
or mandatory verified-email status here. Store source documents, if approved,
in a separately access-controlled evidence store; audit records should hold
references and decision metadata, not copies of documents, raw tokens, or
unnecessary personal data. Evidence access, challenge protections, retention,
deletion, and exception rules remain policy dependencies.

The proposed owner must affirmatively accept the specific request and proposed
`owner` role before final approval. Acceptance is distinct from the requester
submitting the request, including when both identities are the same. Bind any
future challenge to the request and intended owner, consume it once, and store
only a digest. A challenge or acceptance does not create membership or access.
Changing the proposed owner invalidates the previous acceptance and requires
fresh acceptance and review. Recommend seeking acceptance only after successful
initial verification. The current request API has no applicant-response or
owner-acceptance endpoint; those are future implementation dependencies. Do
not assume verified email is required; the
identity-assurance method, channel, expiry, and eligible owner requirements
must be approved.

### Proposed authorization boundary and reviewer capabilities

The proposed reviewer identity is an authenticated platform actor with an
explicit provisioning-review permission, separate from every institution
membership role. Prefer a narrowly scoped permission for request-review
actions; a future platform role may group that permission for administration,
but role assignment must not itself broaden its scope. The permission,
assignment authority, eligible reviewer population, and grant/revocation
workflow do not exist. Revalidate authorization against current server-side
policy on each request. Deny by default, including when a permission or
decision record is missing, ambiguous, stale, or cannot be checked.
Institution administrators and owners are not platform reviewers by virtue of
membership. Django `is_staff`, `is_superuser`, and model/admin access do not
grant provisioning-review authority.

The following action boundaries are recommendations under Proposed decision
`PLAT-02`, not current API capabilities:

| Action | Proposed authority and boundary |
|---|---|
| View submitted requests | A reviewer with the explicit view capability may see only requests in the review scope granted to them. Return only applicant information needed for the assigned review. Applicant self-service remains limited to the authenticated requester's own requests; a proposed owner receives only the information needed for request-specific acceptance. |
| View evidence | A separately explicit evidence-view capability is recommended because source material may contain sensitive personal or institutional information. Restrict it to the assigned request and approved purpose; do not expose raw evidence through general request-list or detail responses. |
| Record verification outcomes | Only an authorized verifier may append a verification outcome and findings for an in-scope request. The verifier must not be the requester or proposed owner. Outcomes are `verified`, `not_verified`, or `inconclusive`; an inconclusive result cannot satisfy the approval gate. |
| Request additional evidence | An authorized reviewer may request specific, policy-permitted information, with a reason and applicant response deadline under approved policy. Do not disclose another institution's existence, evidence, or identity. |
| Return for correction | An authorized reviewer may return a request to the applicant only with a recorded reason and required correction. The requester may respond to their own request; only an authorized reviewer may assess the response and move it back into review. |
| Approve or reject | Only an independently authorized final approver may record a final decision after required checks and conflict disposition. Approval requires successful verification and owner acceptance. Rejection requires a reason. The approver must differ from the verifier under the recommended two-person rule and must not be the requester or proposed owner. Neither decision creates membership or activates an institution. |
| Withdraw | Only the authenticated requester may withdraw their own unprovisioned, nonterminal request. A reviewer or operator must not impersonate the requester or withdraw on their behalf. Withdrawal is terminal; after provisioning, institution lifecycle rules apply. |
| Expire | Expiry may occur only under an approved deadline and notice policy while an applicant action is outstanding. Recommend a policy-driven system transition rather than discretionary reviewer action; any authorized administrative correction must preserve the original expiry event and record its reason. |
| Resubmit | A withdrawn, expired, or rejected request remains terminal. A subsequent application uses a new request ID and repeats required review. Any allowed link to prior requests must be privacy-safe and policy-authorized; no reviewer may silently reactivate a terminal request. |
| Reopen or correct a completed decision | Do not reopen terminal `rejected`, `withdrawn`, `expired`, or `provisioned` requests under the proposed state contract. Correcting a recorded decision requires a separately authorized, attributable superseding event that retains the original and states the reason; it does not silently rewrite history or change terminal status. A reconsideration requires a new request ID and review, unless the product owner explicitly approves a different policy. An `approved` request may return to review before provisioning only through the defined transition and recorded reason. |

The requester and proposed owner must not view reviewer-only notes, internal
security signals, raw evidence, or other applicants' records. Reviewer access
to applicant data and evidence must be purpose-limited, least-privileged, and
audited. Record applicant/evidence reads with the reviewer identity, action
and scope, timestamp, purpose, outcome, request identifier, and relevant
decision identifier. Do not log raw evidence or treat a reviewer permission
as cross-tenant access to institution data or a general support grant.

Every review or decision event should record the acting reviewer identity,
action, outcome, timestamp, reason or justification, request identifier, and
the relevant verification or decision identifier. Keep verification and final
approval as separate attributable records, including distinct actor and
timestamp fields; preserve superseded decisions and correction history. Deny
unauthorized reads and changes server-side, do not allow clients to supply or
overwrite actor, outcome history, or decision identifiers, and protect audit
records from ordinary reviewer mutation or deletion. Define audit readers,
retention, integrity protection, and emergency access before implementation.
Any exception to separation of duties must be narrowly defined and approved
in policy before implementation, with a recorded rationale and independent
post-action review; no exception is inferred from staff, superuser, support,
or institution-admin status.

### Applicant visibility and notifications

Recommend that an authenticated requester can see their request state,
submission timestamps, applicant actions needed, response deadlines when
defined, and the final decision with a concise, non-sensitive reason. The
proposed owner should receive only the information needed to identify and
accept or decline the request. Neither party should see reviewer-only notes,
raw evidence, internal security signals, or another institution's existence,
identity, or request details. A slug/name conflict should be explained without
confirming a competing tenant.

Notify the requester when the state changes or applicant action is required;
notify the proposed owner when acceptance is requested and of its approved
deadline. Recommend authenticated in-product status as the reliable source of
truth and notifications as advisory. Channel, delivery retries, templates,
contact verification, notification preferences, and the point at which
disclosure by email is safe all require policy. Do not assume email is
verified, and do not treat notification delivery, opening, or failure as
consent, acceptance, approval, or a state transition.

### Failed, abandoned, duplicate, and conflicting requests

- Recommend idempotent submission: the same requester and idempotency key with
  the same payload returns the same request; key reuse with a different
  payload is rejected. Key scope, storage, and retention need approval.
  Submission retries must never create an Institution. Rate limits and abuse
  monitoring require a defined operational owner and deployment controls.
- Record a proposed, plausible duplicate or competing claim for independent
  review. Matching signals may include identifiers approved by policy, but a
  name or slug match alone cannot establish identity or trigger rejection,
  merge, owner reassignment, reservation, or applicant disclosure. Review
  conflicts using approved evidence and authority; never reveal another
  institution's private details. Slug collisions must not create a second
  institution; define a safe response and alternative-slug workflow before
  implementation.
- Request and owner-challenge expiry are separate events. Expiry applies only
  at a defined, approved deadline while an action is outstanding; notify
  affected participants under the approved schedule. No duration, grace
  period, resubmission limit, or evidence-retention period is set here.
  Revoke outstanding challenges on decline, replacement, withdrawal, expiry,
  or rejection, and never retain raw challenge tokens.
- Approval is a recorded decision, not a partially completed tenant. If
  institution, membership, request-state, or success-audit writes fail,
  rollback the entire provisioning transaction. The request remains approved
  and has no institution or membership; record a failed-attempt event only
  after rollback succeeds, in a separate transaction, and never record it as
  a successful provisioning event. Retry only through an authorized,
  idempotent operation. If new evidence or a conflict invalidates approval,
  return the request to review with an attributed reason rather than
  provisioning automatically.
- A requester may withdraw an unprovisioned request. Withdrawal is a terminal
  request outcome, not a cancellation of a created institution. After
  provisioning, abandonment follows institution lifecycle and owner
  succession rules; it does not delete the institution or waive the
  available-owner invariant.

### Existing institution owner assignment

Before enabling owner-dependent workflows, perform a reviewed, institution-
by-institution assignment; never infer an owner by promoting all or any
`institution_admin` memberships. Recommended migration sequence:

1. Inventory every institution and its status, current memberships, account
   availability, duplicate/conflicting identity claims, and pending legal or
   operational holds. Closed institutions are exempt from the non-closed
   invariant but must receive an owner through the recovery process before
   reopening.
2. Collect an explicit proposed owner for each `draft`, `active`, and
   `suspended` institution. Verify identity and eligibility using the
   product-owner-approved process; obtain the person's explicit acceptance
   and required independent approval. The person must have an active account
   at assignment to satisfy the available-owner invariant. Do not define an
   unapproved evidence or email-verification requirement in the migration.
3. Produce a reviewed assignment manifest mapping institution ID to accepted
   owner user ID, evidence reference, verifier, approver, and decision. Use
   two-person review for ambiguous or contested assignments. Resolve
   conflicts before applying changes; do not choose the most privileged or
   most senior-looking current member by default.
4. After the owner-role schema migration, apply each institution's assignment
   in an atomic, idempotent transaction under the approved lock protocol.
   Promote an existing membership only with explicit approval and record its
   previous/new role; because membership has one role, the former role is
   replaced, not retained implicitly. If the person has no membership, create
   the active owner membership in the same transaction. Preserve suspended
   or removed membership history; reactivate only through an explicitly
   approved assignment.
5. While backfill is incomplete, keep owner-dependent APIs and writes disabled
   and prevent uncoordinated owner-affecting changes, using a defined
   maintenance/write-freeze window for the backfill. Validate that every
   non-closed institution has at least one available owner before enabling
   the invariant guard or owner workflows. If any institution is unresolved,
   do not declare the invariant established or enable workflows that rely on
   it; resolve it through the recovery path first.

Each assignment must have an auditable actor, independent approver, target,
institution, prior/new membership state, evidence reference, reason, and
outcome. The current model has no `owner` value or audit record; this is a
future migration and controlled backfill, not a description of existing data.

### Outstanding provisioning decisions and recommendations

The following are recommendations, not accepted decisions. Product-owner
approval is required before implementation.

| Decision | Alternatives and trade-offs | Recommendation | Product-owner input still required |
|---|---|---|---|
| Creator eligibility | Any authenticated account is simplest but increases abuse and low-quality requests; eligibility limited to a narrower verified representative pool may reduce abuse but excludes some legitimate institutions and requires policy/support. | Require an authenticated active account to submit; decide any additional eligibility before launch. The request itself grants no membership or tenant access. | Which persons/entities may request; whether email/account verification is required and how it is established. |
| Institution and representative verification | Self-attestation is low-friction but weak against impersonation; human verification can assess context but costs time and consistency; automated/third-party checks may scale but add coverage, accuracy, privacy, and vendor risks. | Require an explicit verification decision before provisioning, but do not prescribe evidence types, providers, thresholds, or exceptions in architecture. | Acceptable evidence sources, required identity/authority checks, alternate paths, exception handling, verifier qualifications, and evidence access/retention. |
| Initial owner selection and acceptance | Automatically assigning the creator is simple but assumes authority and consent; nominating a separate owner adds a step but makes the accountable party explicit. | Require a named, eligible active-account owner and their affirmative institution-specific acceptance, distinct from request submission. Never infer ownership from `institution_admin`; retain one membership role. | Owner eligibility and identity-assurance method; acceptance channel and expiry; whether one or multiple initial owners are required. The final-owner invariant requires at least one available owner, not a two-owner minimum. |
| Platform review and separation of duties | A single reviewer is simpler but concentrates evidence review and approval; distinct verifier and approver improve independent review but require staffing and can add delay. | Recommend an explicit platform-only permission, default-deny checks, no creator/proposed-owner review or approval, and a distinct verifier and approver; define action-level limits and immutable decision history under Proposed decision [PLAT-02](./decisions/TENANT_AND_AUTH_DECISIONS.md#plat-02--provisioning-review-authority-and-separation-of-duties--proposed). These are recommendations, not existing roles or privileges. | Who may grant review capability; eligible reviewer population; whether the two-person rule is mandatory, exception handling, escalation, emergency access, evidence-view scope, audit policy, and operational staffing. |
| Request states, withdrawal, and expiry | A small status set is simpler but can hide required work; explicit workflow states improve attribution but add transitions and operational controls. | Use the Proposed state and transition contract above; requester withdrawal is terminal before provisioning, and expiry applies only to defined outstanding actions after notice. Terminal resubmission creates a new request and repeats review. | Acceptable states, decision/review SLAs, information-response and owner-challenge deadlines, notice/grace periods, approval-to-provisioning lifetime, resubmission eligibility/limits, and whether an expired request can ever be re-opened. |
| Verification evidence and outcomes | Self-attestation minimizes collection but is weak; collected evidence can improve decisions but introduces privacy, security, access, and retention risks. | Record distinct verified, not-verified, or inconclusive findings and non-sensitive evidence references; collect only evidence approved for a defined criterion. Do not prescribe sources, require verified email, or retain documents by default. | Evidence rubric, accepted sources, alternate paths, thresholds, exceptions, secure evidence store/access, retention/deletion, and verifier qualifications. |
| Initial owner acceptance | Treating submission as consent is simple but assigns authority without the proposed owner's assent; request-bound acceptance makes consent attributable but needs identity assurance and challenge controls. | Require explicit request-specific acceptance after successful initial verification and before final approval; owner change invalidates prior acceptance. Recheck that the accepted owner account is active at provisioning. Acceptance grants no membership or tenant access. | Owner eligibility, identity assurance, delivery channel, challenge security/expiry, decline and replacement behavior, whether multiple initial owners are allowed, and handling if the accepted account becomes inactive before provisioning. |
| Duplicate and conflicting claims | Automatic matching or rejection is fast but risks false matches, tenant enumeration, and wrongful denial; independent review is safer but needs capacity and a conflict protocol. | Treat matches as review signals, not proof; do not merge, reserve, reject solely on a name/slug match, or disclose another tenant. | Matching signals, conflict authority, slug collision/alternative path, resubmission policy, applicant explanation, and privacy-safe escalation. |
| Applicant visibility and notifications | Detailed review disclosure aids applicants but may expose evidence or another institution; minimal updates protect privacy but can frustrate applicants. | Show the requester's state, required action, final decision and a safe reason; notify the proposed owner only to obtain acceptance. In-product status is the source of truth; delivery does not change state. | Notification channels, contact verification, delivery retries, templates, preferences, actionable deadlines, reason detail, and disclosure rules. |
| Provisioning timing and failure | Creating a tenant at request time simplifies setup but leaves abandoned/unverified records; a request-only record until approval avoids partial tenants but needs a request workflow. | Keep requests separate; after all approved gates pass, create `draft` Institution, active owner Membership, success audit, and `provisioned` request state atomically. On failure, roll back all four effects and preserve the approved request for an authorized retry. | State contract approval, idempotency key scope/retention, retry authority, failure/conflict categories, rate limits, and audit/notification behavior. |
| Activation | Activating during provisioning shortens time-to-use but conflates checks and may expose a tenant prematurely; separate activation makes readiness auditable but adds a step. | Keep approval/provisioning distinct from activation; preserve `draft` status and current tenant resolver behavior, then use the separately proposed activation approval in INS-01/02. | Setup/readiness criteria and whether all activations need independent platform approval. |
| Existing-institution assignment | Bulk-promoting administrators is easy but invents consent/authority and can transfer control incorrectly; individual review is slower but attributable and contestable. | Assign each institution explicitly using a reviewed manifest, owner acceptance, an approved verification/approval process, and atomic writes. Freeze owner-dependent writes during backfill; never auto-promote any administrator. | Per-institution owner choices, evidence/eligibility exceptions, review authority, treatment of closed or contested institutions, and acceptable migration window. |
| Audit and evidence handling | Retaining extensive source documents improves later review but increases privacy/security exposure; retaining only decision metadata reduces exposure but may limit re-review. | Append attributed request, verification, information request/response, owner acceptance/decline, conflict, approval/rejection, withdrawal/expiry, provisioning attempt/success/failure, and activation events. Keep successful state and audit writes atomic; never log raw challenges or unnecessary evidence. | Required fields, evidence store/access, retention/deletion, failed-attempt logging, audit readers, and any external integrity controls. |

## 3. Ownership representation

### Selected direction

Represent institution ownership with a dedicated `owner` value on the
institution's Membership role, distinct from `institution_admin`. Do not
equate ownership with Django `is_staff`, `is_superuser`, global permissions,
or platform support access.

### Proposed semantics

1. **One Membership row per person/institution remains the relationship.**
   Multiple owners are supported as multiple users, each with an active
   Membership whose role is `owner`. The existing unique pair constraint is
   compatible with this; one user cannot create duplicate memberships in the
   same institution.
2. **One role per membership.** The current schema has a single role column,
   not a role set. A person cannot simultaneously hold `owner` and
   `institution_admin` on the same membership without a schema redesign.
   Recommend retaining the single-role model. An owner may perform a defined
   subset of ordinary administrative operations only when the corresponding
   view explicitly permits `owner`; this is explicit permission reuse, not
   implicit role inheritance. Final grants belong in the separately approved
   role/action matrix.
3. **Ownership is not unrestricted data access.** Owner status should cover
   institution governance and narrowly approved settings/membership operations.
   It should not by itself grant access to all student, safeguarding,
   assessment, results, finance, or export data. Those still require
   purpose- and object-scoped authorization.
4. **No self-elevation.** A current owner or separately authorized,
   auditable recovery operation must approve another user's owner assignment.
   An institution administrator cannot make themselves owner. A client
   supplied role, membership ID, or institution ID is never authority.
5. **Bootstrap assignment.** Recommended default: create an institution in
   `draft` and assign its initial active owner membership in the same database
   transaction. The owner is the authenticated creator or a person selected
   by an explicitly authorized provisioning actor; if the selected owner is
   not the creator, require that person's explicit acceptance. Ignore/reject
   a client-provided role. Creator eligibility, verification, self-service
   abuse controls, and platform provisioning authority remain product-owner
   decisions. Email verification is not currently implemented.
6. **Ordinary administration.** Recommend permitting owners to perform a
   reviewed set of routine institution-administration operations, but not
   treating `owner` as a synonym for `institution_admin`. Each operation must
   list both roles explicitly where appropriate. Sensitive administrator
   grants remain denied unless separately approved.
7. **Multiple owners and transfer.** Support more than one active owner to
   allow continuity. A transfer promotes an eligible active member to owner
   before demoting/removing the outgoing owner, in one transaction. Require
   the incoming owner's explicit acceptance and approval by an existing
   authorized owner or the separately approved recovery authority. Audit the
   old/new owner, reason, initiator, approver, and outcome. The outgoing owner
   may remain an active `institution_admin` only if that is the explicitly
   selected new role.
8. **Relinquishment.** An owner may demote or leave only if another available
   active owner remains after the transaction. Otherwise require an atomic
   transfer/add-owner operation first.
9. **Suspension, removal, and disabled accounts.** An owner membership with
   `suspended` or `removed` status does not count toward the invariant. An
   inactive global user (`User.is_active=False`) is unavailable and does not
   count either. Preserve removed membership history. Before global account
   deactivation, examine every non-closed institution where the user has an
   owner membership. Reject the entire deactivation if any such institution
   would have no other available owner; otherwise deactivate the account
   without changing membership states. Do not accept a client-supplied subset
   of affected institutions or automatically promote another member. Account
   reactivation does not change memberships; an unchanged active owner
   membership becomes available again when the account is active.
10. **Succession and recovery.** One available owner is the invariant; a
    second active owner is recommended for continuity but is not mandatory.
    If no available owner remains because of legacy data, compromise, or an
    exceptional operational failure, freeze ordinary ownership/lifecycle
    changes and use a separate platform recovery path. Require identity and
    authority evidence, an eligible successor's explicit acceptance, two
    distinct platform actors (requester/executor and independent approver),
    a reason, and a recorded review. The recovery transaction restores or
    assigns an owner and records its audit event atomically. For a closed
    institution, recovery and `closed` → `suspended` reopening are one
    transaction; absent an eligible accepted successor or independent
    approval, leave it closed. Do not silently elevate an administrator.
    No recovery role or workflow exists today.

## 4. Final active-owner invariant

### Recommended invariant

After the owner-role migration and before owner-dependent workflows are
enabled, establish this target invariant: at every committed database state,
each institution whose status is `draft`,
`active`, or `suspended` must have at least one Membership for that institution
with `role = owner`, `status = active`, and an associated User with
`is_active = true`. These are the only qualifying values; an
`institution_admin`, suspended/removed membership, or inactive account does
not count. The institution and initial owner membership must be created in
one transaction. Preserve an available owner through `draft`, `active`, and
`suspended` so reinstatement retains an accountable owner.

Immediately before an authorized closure commits, an available owner must
request closure and be identified in the closure event. Once status is
`closed`, the minimum-owner invariant no longer applies; subsequent owner
membership/account cleanup is governed by the approved retention policy.
Reopening is a distinct recovery operation and must not commit a non-closed
institution without an available owner.

This invariant does not grant tenant API access while an institution is
suspended or closed. The existing resolver continues to govern ordinary
tenant access.

### Global account deactivation

Deactivation is a change to the user's availability in every institution, not
a per-institution membership operation. In one transaction, lock the target
User, then re-query all institutions in which that user currently has an
owner membership, and lock every affected non-closed Institution in UUID
order. Re-read all memberships and owner account states after the institution
locks. Permit deactivation only if each affected institution retains at least
one other available owner; otherwise reject the whole operation with no
account or membership change. Closed institutions do not block deactivation.
Do not silently suspend memberships, promote another member, or partially
disable an account based on only some institutions. Reactivation restores
availability for unchanged active owner memberships but does not restore
suspended or removed memberships.

### Transaction and database strategy

Use one shared PostgreSQL lock protocol for every transaction that can change
whether an owner is available: initial/additional owner assignment, transfer,
relinquishment, membership role/status changes, ownership recovery/succession,
global account activation/deactivation, and institution lifecycle changes
that affect the invariant.

1. Start `transaction.atomic()` on the primary PostgreSQL database.
2. Lock every known relevant global User row that participates in the
   operation (actor, assignment/transfer/recovery participants, or account
   whose status is changing) with `select_for_update()` in deterministic UUID
   order. For account deactivation, the target User row must be among these
   locks; once the sorted known User-lock set is held, discover the affected
   institution set. Any pre-lock membership lookup is discovery only, never
   authorization or final invariant evidence.
3. For global account deactivation, after locking the target User row,
   re-query all institutions in which that user currently has an owner
   membership. Do not use an institution list discovered before acquiring the
   User lock. For other workflows, resolve the affected institution set from
   their requested membership/transfer targets.
4. Lock all affected Institution rows with `select_for_update()` in
   deterministic UUID order.
5. After both lock sets are held, re-read and validate actor/target account
   status, membership role/status, institution status, current active-owner
   set, and the proposed resulting invariant. Do not trust pre-lock reads.
6. Apply all membership, account, and lifecycle changes plus their successful
   audit event atomically. Reject any transition that would leave a non-closed
   institution without an available active owner; do not leave partial changes.
   The exact external conflict/retry contract remains unapproved.

The lock set is for users whose rows this operation reads as its authorization
principal or mutates, not every owner whose status is counted. Current owner
membership and account states are re-read after the affected Institution rows
are locked. Every operation that changes a membership role/status or a
relevant account's active state must itself acquire that Institution lock
before persisting; this serializes those changes against the invariant check.
If an operation discovers that it must mutate or authorize against an
additional User row after locking Institutions, it must roll back and restart
with the complete User set sorted before acquiring any Institution lock.
Never acquire a newly discovered User lock while holding Institution locks:
that reverses the order and can deadlock.

When both operations follow this protocol, it closes the
account-deactivation/assignment race because they serialize on the same
global User row for the user whose availability is changing. If deactivation
wins, assignment waits and then sees the account disabled when it revalidates;
if assignment wins, deactivation waits, re-queries owner memberships after
obtaining the User lock, discovers the new institution dependency, and locks
that institution before validating whether deactivation can proceed. It
cannot miss a committed assignment to that user by relying on an earlier
institution list. This is a property of the proposed protocol, not a guarantee
of current code or uncoordinated writers.

Every relevant write path must participate in this protocol; the locking
proposal does not itself enforce that requirement. No path may lock an
Institution and then request a User lock, or acquire multi-row locks in an
unstable order. In particular, owner services, lifecycle/recovery workflows,
account administration, Django admin actions, bulk operations, management
commands, background jobs, and direct SQL must not silently use conflicting
paths. Retry only recognized transient deadlock/serialization failures, by
restarting the entire transaction with the same deterministic order and an
idempotency strategy.

An ordinary SQL `CHECK` cannot enforce a cross-row minimum owner count. Model
validation, an unlocked count, Membership-row locks alone, or a service
convention alone do not prove universal enforcement. OWN-04 recommends a
service protocol plus a PostgreSQL deferred invariant guard; the guard's
design, approval, and coverage remain unresolved. Do not claim universal
invariant enforcement until that boundary is approved, implemented, and
validated for every supported and alternate write path.

### Conflict, retry, and audit behavior

- A stale request, actor who lost owner status, or final-owner removal attempt
  is rejected as a business conflict (proposed HTTP 409 for APIs), with no
  partial role change.
- Retry only recognized transient database serialization/deadlock failures,
  with a small bounded retry count and an idempotency strategy. If retries are
  exhausted, return an explicit retriable service error; do not disguise it as
  success. The exact retry and HTTP contract remains to be approved.
- Audit committed changes in the same transaction. Record rejected attempts
  after rollback through a separate safe audit path if the security policy
  requires them; a failed transaction must not create a success-shaped event.
- Avoid logging credentials, session secrets, or unnecessary student data.

## 5. Institution lifecycle

### Existing values and compatibility

The model currently uses `draft`, `active`, `suspended`, and `closed`; the
database check constraint accepts exactly these values. Some older proposal
text refers to `onboarding`. This proposal uses `draft` for the pre-activation
state and does not add or rename a status. Treat `onboarding` as proposed
product terminology that maps to existing `draft`, not as a current status.
Adding a new status later would require a reviewed model/constraint migration,
data mapping, API/schema update, and lifecycle tests. No status migration is
proposed here.

### Recommended transition table

This is the recommended contract, not an implemented or approved workflow.
“Platform approver” means a separately authorized platform governance actor;
it is not an institution membership role, `is_staff`, or `is_superuser`, and no
such actor/workflow currently exists. A transition that requires platform
approval must be approved by a different human actor from its requester and
executor. An emergency suspension may execute before review only to contain an
immediate risk; a different platform approver must review it within the
product-owner-approved deadline.

| From | To | Initiator | Approver / executor | Required preconditions and outcome |
|---|---|---|---|---|
| Not created | `draft` | Authenticated eligible creator requests creation, or authorized provisioning service provisions | Creation service atomically creates the institution and initial owner membership | Eligible creator/provisioner; owner is the creator or has explicitly accepted; no public business access is implied. |
| `draft` | `active` | Active owner requests activation | Independent platform provisioning approver verifies and approves | Available active owner; identity/institution checks and required configuration complete. |
| `draft` | `suspended` | Platform security/compliance initiates | Authorized platform actor executes; separate approver reviews | Immediate, evidenced security/compliance hold; ordinary tenant routes become unavailable. |
| `draft` | `closed` | Active owner requests cancellation | Independent platform approver approves | Provisioning obligations and retention/legal/export obligations reviewed; active owner recorded. |
| `active` | `suspended` | Owner may request; platform security/compliance may initiate emergency action | Authorized platform actor executes; independent approver reviews an emergency action | Recorded reason, scope, actor, evidence, and remediation path. Ordinary tenant access is blocked. |
| `active` | `closed` | Active owner requests closure | Independent platform/compliance approver approves | Retention, legal hold, billing/contract, export, backup, and dependent-workflow review; available owner and all approvals recorded. |
| `suspended` | `active` | Active owner requests reinstatement | Independent platform approver verifies remediation and approves | Suspension cause resolved; available owner and institution checks pass; reinstatement event recorded. |
| `suspended` | `closed` | Active owner requests closure, or platform/legal process initiates it | Independent platform/compliance approver approves | Closure obligations and retention/legal review complete; available owner recorded for an owner-requested closure. |
| `closed` | `suspended` | Authorized platform recovery process only | Different platform approver independently approves the recovery/reopen request | Restore or assign an eligible, accepting available owner and transition in the same transaction; record evidence, reason, actors, and outcome. If preconditions fail, leave closed. |
| `closed` | `draft` or direct `active` | Not allowed | Not applicable | No direct transition. A distinct recovery may only reopen to `suspended`; ordinary approval then governs `suspended` → `active`. |

All other transitions are denied by default. In particular, do not move an
institution back to `draft`, reopen it directly to `active`, or hard-delete it
through ordinary product workflows.

### Lifecycle and access behavior

- Existing tenant resolution permits `draft` and `active` context for an active
  member. Keep that contract; `draft` access is for explicitly scoped setup
  functions, not a blanket grant to future business APIs.
- `suspended` and `closed` remain unavailable to ordinary tenant APIs (current
  behavior: 404). Owners do not bypass this gate. A recovery or support route,
  if approved, must be separate, purpose-bound, and audited.
- The final-owner invariant applies before and after reopening: `closed` →
  `suspended` cannot commit without an available active owner. Lock ownership
  participants before the Institution row, validate and change lifecycle in
  the same transaction. If no owner is available, a separately approved
  recovery must verify and assign/restore an eligible person's accepted owner
  membership and reopen atomically. Otherwise, keep the institution closed.
  There is no direct `closed` → `active` path.
- Institution lifecycle changes do not silently change Membership status or
  session state. Each request still resolves current institution and
  membership status; account deactivation and session invalidation follow
  their own approved contract.
- `closed` is terminal for ordinary workflows. Only the independent,
  evidence-based platform recovery process may reopen it, staged through
  `suspended`; an existing owner cannot bypass the platform approval.

## 6. Required audit events

The future audit store should be append-only. Pre-provisioning events are
request-scoped and linked to institution-scoped events at creation; each event
must include a stable event ID, UTC timestamp, institution ID when one exists,
actor identity
(user or explicitly identified system/platform actor), action, target
membership/user where applicable, previous and resulting role/status,
reason/purpose, outcome, and request/correlation ID. Record the initiator,
executor, and approver as distinct attributed principals where their roles
differ; one person must not satisfy a required independent approval. A global
account deactivation affecting multiple institutions must be traceable from
each affected institution, with one correlation ID linking the atomic
operation. Record only the minimum metadata needed; never store credentials,
session tokens, invitation secrets, or unnecessary student payloads.

| Event | Required detail |
|---|---|
| Provisioning request and state transition | Immutable request ID, requester, submitted identifiers, prior/new state, actor, timestamp, reason, idempotency outcome, and correlation ID; request-scoped until an Institution exists |
| Applicant information request/response | Reviewer, requested fields/reason, response actor, timestamps, and outcome; do not copy unnecessary evidence into the audit record |
| Institution verification | Verifier, policy/criteria version, non-sensitive evidence references, identity and representative-authority findings, conflict references, outcome (`verified`, `not_verified`, or `inconclusive`), reason, and timestamp |
| Provisioning approval/rejection or return to review | Final approver, distinct verifier/requester/proposed owner where required, verification and acceptance references, conflicts/exceptions reviewed, prior/new state, decision, reason, and timestamp |
| Initial owner acceptance or decline | Authenticated target owner, request ID, accepted role, challenge outcome, timestamp, and resulting state; never the raw token |
| Duplicate/conflicting claim | Request ID, reviewer, non-sensitive conflict category/reference, disposition, reason, timestamp, and outcome without exposing another institution |
| Request withdrawal or expiry | Requester or system actor, request ID, prior/new state, reason/deadline and notice references, timestamp; never disclose another institution |
| Institution provisioning attempt/success/failure | Request, creator/provisioning actor, verifier, approver, initial owner, institution if committed, evidence/acceptance references, reason/category, timestamp, and transaction outcome; success is atomic with Institution, Membership, and request state |
| Owner addition | Initiator, approving owner/platform actor, target identity, prior/new membership state, reason, and acceptance |
| Ownership transfer | Outgoing and incoming owner IDs, initiator, approver(s), both membership changes, reason, and atomic outcome |
| Owner relinquishment/removal | Actor, affected owner, successor owner(s), resulting membership role/status, reason, and invariant check outcome |
| Owner suspension/reinstatement | Actor, affected owner, reason/evidence, approver, prior/new status, and resulting available-owner count |
| Global account deactivation | Account actor/approver, target user, every affected institution, owner-state validation, reason, and atomic outcome |
| Ownership succession/recovery | Requester, unavailable owner(s), evidence, independent approver, successor identity, scope/expiry if platform-assisted, and review outcome |
| Institution activation | Owner initiator, independent approver, setup/verification references, old/new status, owner at activation, and outcome |
| Institution suspension | Initiator/executor, reason/evidence, scope, approver or emergency-review deadline, old/new status, and outcome |
| Institution reinstatement | Requester, remediation summary/reference, approver, old/new status, and outcome |
| Institution closure | Initiator, approver(s), reason, retention/legal/export checks, active owner at closure, old/new status, and outcome |
| Institution reopening | Platform recovery actor, independent approver, justification, old/new status (`closed` → `suspended`), and outcome |

Successful state changes and their success audit records commit in the same
database transaction; failure to insert the event rolls back the state change.
In particular, Institution creation, initial active owner Membership,
`provisioned` request state, and their success audit events form one atomic
transaction. Approval is recorded separately before this transaction; a
provisioning failure leaves the approved request and creates no partial tenant.
After a rejected transaction has rolled back, any separately recorded
operational/security event must be explicitly marked as a failed attempt and
must never represent a committed change. Ordinary application database roles may insert/read audit events as
authorized but must not update/delete them. Use database privileges and an
immutable-write guard, separate table ownership from the application role, and
restrict privileged maintenance. A database owner/superuser can bypass these
controls, so privileged access must be tightly limited and independently
reviewed. Audit reader/export authorization, retention, external tamper
evidence, and emergency access require separate policy decisions.

## 7. PostgreSQL concurrency test strategy

Use PostgreSQL-backed transactional tests in the existing CI job. SQLite tests
may check service validation and response mapping but do not prove row-lock,
transaction-isolation, or concurrent final-owner safety.

Required PostgreSQL-backed cases before enabling owner workflows:

1. **Bootstrap atomicity:** concurrent institution creation/initial-owner
   assignment never commits an institution without its initial active owner.
   The distinct creator/owner User rows are locked in UUID order before the
   new Institution row is created.
2. **Account deactivation versus owner assignment:** race deactivation of a
   user with assigning that same user as owner in another institution. If
   deactivation obtains the User lock first, assignment must block, then fail
   after observing the disabled account. If assignment obtains it first,
   deactivation must block, re-query memberships after acquiring the lock,
   discover and lock the newly affected institution, then either reject
   deactivation for violating the invariant or proceed only if another
   available owner remains.
3. **Account deactivation versus ownership transfer:** race deactivation of an
   outgoing or incoming owner with a transfer involving that user. The shared
   User lock serializes the outcomes; the later transaction re-reads roles and
   account status and either safely commits or fails without partial changes.
4. **Two concurrent final-owner removals:** start with two available owners
   and concurrently remove, suspend, or demote each. One may commit; the
   second must block on the shared user/institution lock, re-read state, and
   fail if it would remove the last owner. Assert no committed zero-owner
   state.
5. **Overlapping transfers:** concurrently transfer ownership across
   overlapping users and institutions. Lock all participant User rows and
   Institution rows in UUID order. The later transaction must block, then
   revalidate and either commit a valid transition or fail/retry explicitly;
   assert no deadlock leaves partial changes or violates the invariant.
6. **Closed-institution reopening versus recovery:** race `closed` → `suspended`
   with ownership recovery. Reopening must block on shared User/Institution
   locks, then re-read. If recovery is not committed or no available owner
   exists, reopening fails and the institution remains closed. If recovery and
   reopening participate in the same transaction, both may commit atomically.
7. **Two-owner self-demotion race:** start with exactly two active owners on
   separate database connections. Synchronize both transactions attempting to
   relinquish their own role. One may commit; the other must observe one
   remaining active owner and fail with a conflict. After both finish, count
   must be at least one.
8. **Two-owner removal race:** concurrently attempt to suspend/remove distinct
   owners. Verify no committed schedule leaves zero active owners and the
   losing operation has no partial mutation.
9. **Concurrent transfers:** race transfers to different eligible successors.
   Verify serialized, auditable final ownership, no duplicate membership, and
   at least one active owner at every committed state.
10. **Role/status and account disable:** race owner demotion/removal with
   membership suspension and global user deactivation. Verify all affected
   institutions preserve an available owner or reject the operation.
11. **Institution lifecycle race:** race closure/suspension with ownership
   transfer/removal. Verify lifecycle and ownership rules serialize and the
   audit outcome matches committed state.
12. **Lock ordering/deadlock handling:** exercise multi-institution account
   deactivation with reversed input ordering. Verify deterministic ordering,
   bounded retries on recognized transient errors, and explicit failure after
   retry exhaustion.
13. **Rollback and audit:** force audit insert failure and verify ownership and
   lifecycle changes roll back. Verify rejected attempts do not have a
   success audit event.

Use PostgreSQL, `TransactionTestCase` or equivalent transaction-aware tests,
independent connections/processes, synchronization barriers, bounded timeouts,
and repeatable assertions. Do not use `TestCase` transaction wrapping or one
connection in a way that masks locking. SQLite tests are not substitutes for
real concurrent PostgreSQL transactions or evidence of row-lock safety.
Repeat concurrency cases enough to detect interleavings while keeping
deterministic barriers and diagnostics. Tests must assert database state and
audit rows, not merely HTTP status.

## 8. Database enforcement boundary (OWN-04 — Proposed)

Recommended target: require both service-level transactional authorization and
audit, and a PostgreSQL-specific deferred invariant guard. Neither exists in
the application today. OWN-04 remains Proposed until the project owner
approves permitted writers and PostgreSQL tests prove the chosen database
mechanism.

| Option | Advantages | Limitations and required safeguards |
|---|---|---|
| Strict service-level transactional locking | Reuses the shared User-then-Institution lock order; business authorization and audit attribution remain explicit and testable; simpler portability and migration burden | Guarantees the invariant only for writes that use the protocol. Direct SQL, bulk updates, alternate services, admin actions, commands, and jobs can bypass it unless prohibited or routed through the service. |
| PostgreSQL-specific deferred invariant guard | Can reject covered transactions whose final state violates the invariant, including selected direct/bulk DML that bypasses application services | Does not authorize actors or supply trustworthy initiator/approver audit. Coverage requires checks for Membership writes, `User.is_active`, and Institution creation/status changes, including every affected institution. Cross-row checks are not ordinary `CHECK` constraints. Trigger timing, concurrent visibility, multi-row ordering, deadlocks, transaction-role bypasses, and restore/replication behavior require explicit PostgreSQL design and tests. |
| Hybrid (recommended) | Service provides authorization, validation, deterministic User-then-Institution locks, and atomic audit; database guard provides an independent final-state check for covered writes | Does not cover privileged database-owner/superuser bypass, disabled triggers, or untested maintenance/restore paths. Database roles must restrict ordinary DML bypasses, and all permitted writers must be inventoried and verified. |

The service guarantee applies only when every supported application path uses
the protocol. A database guard can extend the invariant check to ordinary
covered SQL writes but cannot make a bypassing writer authorized or correctly
audited. The guard must validate the transaction's final state, allow valid
intermediate states within bootstrap/transfer/recovery transactions, and
serialize checks consistently with service locks. It must include global
account deactivation across all affected non-closed institutions. A plain
Membership constraint/trigger alone cannot account for changes to
`User.is_active`; a plain account trigger cannot prove membership/lifecycle
consistency. No enforcement guarantee may be claimed until concurrent tests
prove the complete set of permitted paths, including bulk statements and
failures.

## 9. Recommendations and remaining approval

The recommendations in OWN-01 through OWN-04 and INS-01/02 are individually
specified in the decision register; none is marked Accepted. The implementation
contract recommended here is: dedicated `owner` distinct from
`institution_admin`; one accepted, available owner for each non-closed
institution; global deactivation rejected if it would orphan any such
institution; no automatic promotion; exceptional recovery by an independently
approved platform process; ordinary lifecycle transitions initiated by an
owner and approved/executed by a separate platform actor; closure terminal
except for audited recovery to `suspended`; service transactions plus a
PostgreSQL final-state guard; and atomic, protected audit records.

The project owner must still decide:

- Creator eligibility, verification/evidence, abuse controls, and whether
  self-service creation is allowed.
- Which platform governance actors can independently approve activation,
  suspension review, closure, reinstatement, and break-glass recovery; the
  emergency-review deadline and evidence standard.
- How each existing institution receives its initial owner. Do not infer this
  from `institution_admin`; resolve every institution explicitly before
  migration.
- Which ordinary administration actions, if any, are shared with
  `institution_admin`; the owner role itself confers no implicit grants.
- Permitted database writers, database-role restrictions, guard feasibility,
  controlled bypass/restore procedure, and required PostgreSQL proof.
- Closure effects, legal holds, billing, export, backup, personal-data and
  audit retention, audit readers, and external tamper evidence.

Decision status is not implementation status: these recommendations do not
change the current models, session authentication, tenant resolver, or
authorization behavior.

## Related documentation

- [Tenant and authentication decision register](./decisions/TENANT_AND_AUTH_DECISIONS.md)
- [Institution role and permission matrix](./INSTITUTION_ROLE_PERMISSION_MATRIX.md)
- [Multi-tenancy architecture](./MULTI_TENANCY.md)
- [Tenant isolation test strategy](./TENANT_ISOLATION_TEST_STRATEGY.md)
- [Engineering backlog](../engineering/ENGINEERING_BACKLOG.md)
