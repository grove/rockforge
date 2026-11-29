# Project contract

Status: proposed v1. The example is valid TOML, but no loader or runner is
implemented yet. This contract describes a small registered project, not a
general workflow language.

## 1. What the project supplies

| Input | Required meaning |
| --- | --- |
| Mission | A finite target, mandatory outcomes, exclusions, and completion criteria |
| Instructions | Build conventions and how to navigate the repository |
| Architecture and design decisions | Approved system architecture, ADRs or equivalent rationale, component boundaries, interfaces, technology constraints, compatibility promises and expressly delegated adjustment bounds |
| Roadmap | Prepared milestones, binding dependencies and the requirements work advances; task sequencing and decomposition may be delegated |
| Acceptance | Executable checks or explicit external evidence for each mandatory outcome |
| Environment requirements | Toolchain, services, resource needs, and reproducible setup |

Existing documents can fill these roles; a repository does not need a new
`MISSION.md` if its existing plan states the mission adequately. Avoid copying
the same requirements into competing Markdown and YAML roadmaps. A small task
record references the authoritative source and captures the executable acceptance
criteria for its particular revision.

Registration pins a commit and approved design/decision references. Missing
material design decisions or contradictory authority block admission of affected
work rather than authorize agents to settle them. It validates the project file,
referenced paths,
environment, acceptance commands, allowed repository, and installation policy.
F1 supports a local-only disposable Git repository identified by an
installation-assigned local ID and approved canonical source path; no GitHub
ID, credentials or remote writes are allowed. F2 GitHub registration requires
the configured name and observed stable repository ID. Profiles are selected
by installation policy, not candidate-controlled. Credentials are resolved
from installation-owned handles, never committed to the project.

Each mission requirement becomes a record with an ID, source reference,
mandatory/optional designation, required evidence IDs, and completion predicate.
Initial missions use a small prepared task set. Later a planner can propose these
records, but an independent coverage review and controller validation must accept
them before execution. Parsing prose cannot automatically establish that all
requirements were captured. Unmapped mandatory criteria block mission admission
or completion; an empty test set never means success.

## 2. Minimal configuration

The [Rockstream example](../examples/rockstream.project.toml) requests the G1
semantic-kernel target and names an existing fast-check entry point. It does not
claim that G1's prerequisites are already met, configure PostgreSQL, select a
cloud provider layout, or supply all the tests needed for that milestone.
Registration must derive and freeze the complete acceptance mapping before an
autonomous G1 mission can be admitted.

Every listed key is required unless marked optional. Reject unknown keys,
invalid types (including booleans as integers), empty strings, unsafe paths
and nonpositive limits. Relative paths resolve within the pinned source tree.

| Section | Exact v1 keys and types |
| --- | --- |
| Root | `schema_version` integer exactly 1 |
| `project` | `id` nonempty stable string; `repository` string (GitHub owner/name, or installation-registered local source ID in local profile); `target_branch` valid nonempty Git branch name |
| `mission` | `document` relative file path; `target` nonempty requirement/milestone identifier |
| `documents` | `instructions`, `architecture`, `qualification` relative file paths; optional `environment` relative file path; if omitted installation explicitly registers requirements from approved documents |
| `execution` | `max_parallel_tasks`, `attempt_timeout_seconds`, `max_attempts_per_task` positive integers capped by policy; F1/F2 parallel tasks exactly 1 |
| `checks.<id>` | At least one unique check ID; `argv` nonempty array of nonempty strings; `timeout_seconds` positive integer capped by policy; no controller shell interpolation |

The file requests behavior, not authority. The recipe digest, protected inputs,
runner/image, applicability, success predicate, controls and evidence rules
are frozen in the controller-owned registration record, not extra mandatory
TOML keys or candidate-derived settings. The installation validates environment
and pinned setup. The Rockstream fast script is a requested entry point, not a
complete protected baseline or qualified G1 registration.

No credentials, privileged hooks, arbitrary Python imports, role prompts, or
permission grants belong in this file. Relative paths resolve within the pinned
checkout. Reject traversal, symlink escape, missing required files, and malformed
commands. The controller checks types and bounds before invoking an agent.
Every command still runs in the worker boundary; an argument array alone does
not make a repository script trusted.

The installation chooses a pinned worker image and setup recipe satisfying the
project's environment requirements. Setup runs with the same resource/network
constraints as other jobs. A recipe requiring extra services or credentials is
an explicit registration dependency. Do not let an agent silently install tools
on the controller host or substitute a different backend to obtain a pass.

### Autonomous mission boundaries

Registration establishes the prepared design, binding decisions, protected
requirements and explicit adjustment bounds (permitted alternatives/ranges,
constraints, selection criteria and evidence), external inputs and resource
envelope. Record a compact
[project constitution](../DESIGN.md#project-constitution-and-delegated-decisions).
F1 uses static approved requirement/check mappings, pinned design references,
protected design records, task conformance obligations and protected scope.
F3 adds revision-bound proposals for execution replanning and explicitly
delegated adjustments with independent design-conformance review, preserved
obligations and affected-evidence invalidation. A proposal names the precise
prepared grant; absent or contradictory authority grants no adjustment.
Ordinary implementation choices remain autonomous within the prepared design.
Product intent, binding decisions and fundamental design changes are external
owner decisions, not factory tasks. A design conflict is reported with
reproducible evidence and affected dependencies; independent authorized work
continues. Reuse referenced project documents; do not require a new TOML schema
or duplicate their requirements. Initial F1/F2 missions may use a prepared task
set. F3 admits planner-generated tasks, recovery and replanning through the same
validated admission path; the authority boundary does not expand with autonomy.

At F3 a mission also has a predeclared progress/recovery policy and optional
checkpoint cadence or milestone triggers. These are versioned registration
records, not new mandatory v1 TOML fields. A checkpoint report is a projection
of durable evidence, not an approval request. No response means continue under
the incumbent mandate. Only authenticated steering under installation policy
may revise authorized scope or priorities. Changes to binding design or its
adjustment bounds require a separately authorized external revision. Revisions
must name the base
mission/policy, preserve history and consumption, and invalidate affected
evidence. No task, agent or external issue comment can change those permissions.

The handoff for a replacement agent references the current requirement
frontier, source/contract revisions, decisions, failed attempts and
counterexamples, accepted evidence, and unresolved findings. Distinguish
observations from hypotheses; retain provenance and invalidate obsolete claims.
Do not require conversational continuity.

## 3. Task and agent interfaces

### Minimal controller-owned F1 records

These typed logical records are not a new public configuration language. F1.1
implements strict validation and a local fixture; F1.2 adds transactional
storage. IDs are nonempty stable strings; digests and Git IDs are validated
against their algorithms and source identity. Lists of IDs/paths are unique;
limits are positive integers; deadlines are controller-generated UTC values.
Reject unknown fields, dangling references and attempts to broaden authority.
Installation inputs remain outside worker write access.

| Record | Minimum fields and validation |
| --- | --- |
| Installation policy | `policy_id`, `revision`, `profile` (local or github), `repository_identity` (local ID and approved canonical path, or GitHub ID and owner/name), `target_branch`, `worker_image_digest`, `setup_recipe_digest`, `protected_paths`, `allowed_paths`, `allowed_check_ids`, `limits` (attempt count/time, concurrency, CPU/memory/disk, patch/artifact bytes, recovery/cleanup reserve, model request/exposure allowance and applicable total billable-effect allowance), `model_route` (approved route ID or none for fake-agent fixture); F2 adds app credential handles and owned branch namespace; no secrets exposed to jobs |
| Registration | `registration_id`, `policy_revision`, `source_commit`, `contract_digest`, `project_config` (validated v1), `environment_digest`, `mandatory_requirements` (IDs, source references, nonempty `required_check_ids`, `required_observation_ids`, `completion_predicate` as defined below), `checks` (registered records), `approved_claim_mapping` and `incremental_acceptance` (frozen mappings defined below), `mission_allowance` capped by policy |
| Registered check | `id`, `recipe_digest`, `argv`, `timeout_seconds`, `runner_image_digest`, `protected_inputs` (paths/digests or pinned external harness digest), `success_rule` (registered predicate ID: F1 observed status plus required independent observations), `applicability` (F1 always for required checks), `negative_controls` (fixture IDs and expected failures), `expected_evidence`, `trust_assumption` (boundary, assumptions and permitted claim scope as defined below) |
| Prepared task | `task_id`, `registration_id`, `requirement_ids`, `objective`, `exclusions`, `dependencies` (approved prerequisite capability IDs), `allowed_paths`, `required_check_ids`, `required_observation_ids`, `acceptance_cases`, `risk` (ordinary or escalated), `limits` (attempt/time/resource allowance); may narrow scope/limits and add checks, never drop task-mapped or established regression obligations, override protected inputs or alter full requirement predicates |
| Attempt/result | Controller assigns `task_id`, `attempt_id`, `generation`, `base_commit`, `policy_revision`, reservation/deadlines and runtime identity. Agent repeats task/attempt/generation/base/policy, `status` (candidate, blocked, failed), `candidate_patch_ref` (required for candidate), `summary`, `diagnostics`, `findings`, `artifact_refs`. Reject stale or mismatched identity; reports and patches untrusted; only controller records accepted tree/commit and observed evidence |

F1.1 represents each mandatory requirement's completion predicate as the fixed
enum `all_of`: every registered required check and required observation must
have a passing, applicable result for the same registered target revision
and governing identity. Observation IDs reference registered expected evidence
requirements; the list may be empty only if the frozen requirement truly needs
no additional observation. The nonempty check list, observation IDs, predicate
and source reference are mandatory fields; reject unknown predicates, dangling
IDs and omissions of mandatory evidence. No general expression language or
policy interpreter. F1.1 tests the conjunction with small synthetic evidence
records: absent, failing, stale, mismatched-revision or insufficient-trust
evidence must not satisfy it.

### Incremental acceptance and dependency contracts

Keep three distinct predicates, each evaluated against current admissible
evidence at its applicable revision and governing identity:

- **Task acceptance:** all frozen incremental checks/observations and
  applicable protected regression obligations pass. F1 accepts only the
  verified local candidate; F2 task completion also requires authorized
  integration and required post-merge observations.
- **Dependency satisfaction:** the specifically named prerequisite capability
  has its registered evidence predicate satisfied at the applicable base for
  dependent work, not merely a completed task label. In the local-only fixture
  use an accepted local candidate tree; in F2 use the observed integrated
  revision. Verify ancestry/identity and rerun or invalidate evidence on
  changes unless explicitly approved relationships support reuse.
- **Requirement completion:** the unchanged full mandatory `all_of` predicate
  passes at the applicable qualified revision. Task acceptance and a subset
  of established dependencies do not substitute for it. Mission completion
  additionally requires the quiescent boundary in the design.

For F1.1, the installation approves a static `incremental_acceptance` mapping
of task IDs to incremental check/observation IDs, prerequisite capability IDs
and established capability IDs. Each capability has a stable ID and nonempty
all-of evidence set drawn from the approved requirement mapping. Record
always-required baseline checks and the applicable regression floor. Preserve
full coverage of mandatory obligations across planned tasks/capabilities;
reject unknown IDs, uncovered obligations, contradictions and dependency
cycles. A task cannot set its own applicability or defer a mapped obligation.
In F3, independent plan review may approve decomposition within the frozen
mission. Current qualifying evidence on the incumbent can establish a capability
without admitting a change task; all approved predicates, including required
observations, must pass. Preserve coverage and the regression floor. Do not
invent a task completion, PR or merge. F1/F2 task acceptance is unchanged.

Checks for not-yet-implemented capabilities can run and fail, or remain
missing, without blocking an earlier task only if explicitly outside its
approved incremental and regression set. Retain true nonpassing requirement
evidence; never manufacture a pass or `not_applicable` result. Unconditional
baseline, risk-specific and established regression obligations cannot be
excluded. If a future capability is inseparable from an always-required
baseline or invariant, require a different plan rather than weaken that check.

Establishing a capability adds its evidence obligations to the regression
floor for subsequent affected changes. On regression, invalidate dependent
evidence conservatively, freeze affected promotion, stop/revalidate in-flight
dependent work and reject stale results until the prerequisite is re-established.
File paths alone do not prove semantic noninterference.

In a two-task fixture, R1 requires A and B. T1 establishes A while B remains
incomplete; T1 passes its registered incremental and baseline checks and
unlocks T2 using A evidence. T2 preserves A and establishes B. Only current
passing A and B evidence satisfies R1. F1.1 tests the predicates using synthetic
local revisions, without executing workers or claiming a merge. F1.2 onward
persists/enforces these decisions.

Each registered check has a mandatory structured `trust_assumption` record:
`boundary` (in-process or independent external observation), `assumptions`
(nonempty registered conditions), and `claim_scope` (the behavior/evidence
the method can support). Semantic adequacy is an installation-owned approval at registration, not
something a schema or controller can infer from prose. The frozen
`approved_claim_mapping` names claim IDs, source references, required evidence
IDs, permitted producer IDs, required trust boundaries and registered success
predicates, with approving authority and a revision/digest of its rationale.
The approver must justify why the check supports the claim and whether
candidate interference necessitates independent external observation. The
loader verifies approval provenance against installation policy, exact
references, coverage and declared boundary/scope compatibility; it cannot
prove the approval's domain reasoning correct. Reject absent, unauthorized,
contradictory or explicitly unjustified approvals. Agents cannot approve
mappings or broaden claims. F1.1 tests deterministic enforcement with fixtures;
F1.4 demonstrates the producer/trust boundary. Changes require the existing
protected registration process.

For the smallest fixture register policy `local-demo@1`, approved source
`demo`, branch `main`, pinned image/setup and offline caches, allowed
`src/`, protected `tests/baseline/` and `scripts/check.sh`, required
check `baseline` with an independently observable expected result and
explicit trust assumption, and mandatory requirement `R1` with predicate
`all_of`, required check `baseline` and its registered required observations.
Task `T1` advances `R1`, changes only `src/`, has no dependencies and
requires `baseline` in its approved incremental mapping. Include the approved
claim/producer mapping and the two-task predicate case described above. The fixture supplies actual limits, digests and
known-good/bad candidates; placeholders do not pass the loader. A task
with no checks, another registration, widened path or baseline override fails.
F1 needs no delegated-choice or role hierarchy engine.

Paths initially use normalized exact relative file paths and directory
prefixes ending in slash, not a glob or negation language. A path must match
both policy and task allowlists and no protected entry. Check old and new
paths for rename/copy/delete and validate the final tree and content digests.
Reject ambiguous normalization, symlinks and submodules in the initial
profile. Freeze limits and references before dispatch; F1.2 persists
reservation and attempt identity atomically.

### Agent result and role extensions

Agent output cannot contain effective merge, approval, release or permission
instructions. The controller constructs the candidate independently.

At F3, extend validated job/result records for the logical roles defined in
[the design](../DESIGN.md#agent-roles-and-mission-oversight). A role job names
its role/invocation, pinned role instruction version, mission/plan/policy and
source/evidence snapshot, scope and allowance. A result proposes a typed
plan, decision, test, finding, recovery action or priority/containment change
with supporting references; it is not an executable permission grant. The
controller validates freshness, role scope, independence, and authority before
applying any transition. Director and mission-assurance results must remain
separately attributable. The registered risk/decision policy sets bounded
review triggers, finding disposition and resolution rules; roles cannot change
those rules. No new required v1 TOML fields are introduced.

The Codex adapter starts a bounded `codex exec` invocation in the assigned
checkout, requests structured output, and retains its event stream, session ID,
stderr, exit status, and result. Pin the CLI/model configuration and validate
the adapter contract on upgrades. If resuming is useful, use the attempt's
recorded session ID rather than a global “last session.” A fresh invocation with
the durable handoff must remain sufficient; conversation history is not the
system of record. See [Codex references](references.md#coding-agent-orchestration).

Only the controller publishes branches or PRs. A task may originate from a
prepared local record or an eligible GitHub issue under the registered mission.
The controller does not automatically admit arbitrary public issues, external
PRs, or label changes as authorized work. F3 adds bounded planner-generated tasks
using the same admission path.

## 4. Checks and qualification results

The registered acceptance mapping identifies baseline, risk-specific, and
milestone suites. Each check record includes its recipe digest, expected runner,
timeout, success criteria, and applicability rule. The mapping is frozen for
the candidate and supplied by the trusted registration, not recomputed from
whatever check files the candidate happens to contain.

The harness produces an envelope with candidate identity, command and runner,
observed exit code, duration, artifact digests, verdict, and limitations.
Domain-specific payloads can remain project-owned files: SQL comparisons, model
traces, benchmark transcripts, or UI observations. External evidence must name
its accepted producer and relevant workload/environment. A worker fabricating
a file with a favorable verdict is insufficient; use the registered independent
checker and the actual observed run.

The controller evaluates the completeness and consistency of the required set.
Check records also identify negative controls and any protected qualification
fixtures/seeds, with independent assurance of their adequacy as risk requires.
Fixture inputs, expected results and access boundaries belong to the trusted
registration/harness; ordinary candidates cannot redefine them. Retain
revealed counterexamples as regressions and track uncovered obligations.
See [verification assurance](../DESIGN.md#verification-assurance).
It cannot discover a weak oracle merely by validating JSON. Project conformance
must include known bad candidates and negative controls that the independent
check actually detects. Capability/profile qualification links all mandatory
results to the exact candidate and records absent or stale evidence as such.

### Current evidence and contradictory observations

Maintain immutable evidence records and a deterministic effective verdict per
registered evidence requirement. At minimum a record identifies its
`evidence_id`, evidence slot ID, producer ID, run/attempt and controller-assigned
observation sequence, full candidate/revision/contract/policy/environment/
recipe identity, observed outcome (pass, fail, missing or invalid), artifact
digests and any explicit resolution reference. Trusted harness/adapter
observations establish producer identity, not worker self-assertion. The approved
mapping and registered success predicate determine admissibility. Reject or
quarantine unregistered producers and invalid identity/provenance; neither can
supply passing evidence. Stale records remain historical.

The effective verdict derives from admissible observations for the governing
identity, not existence of a historical pass or the newest timestamp. No
admissible pass is nonpassing. A required pending/failed rerun or unresolved
conflicting observation withholds a passing verdict. Pass followed by fail is
nonpassing; another pass alone cannot erase the unresolved failure. A later
admissible failure invalidates affected task/dependency/requirement qualification
and triggers containment. A new revision may be qualified only on current
evidence; changing identity cannot erase outstanding containment obligations.

Only a predeclared bounded resolution procedure with independent registered
evidence and an approved disposition referencing conflicting records may
supersede a same-identity failure (e.g., a demonstrated infrastructure fault
and valid independent rerun). No author override or majority vote. Unresolved
contradictions or exhausted resolution allowance remain nonpassing. Preserve
all records and resolution history. Recompute on identity/mapping/evidence
change; in F1.2 persist effective verdict and invalidation atomically with
affected state transitions. F1.1 tests the pure selection/predicate rules
with synthetic records; F1.4 qualifies actual collection and resolution.

### Protected verification

Registration resolves the baseline recipe and all transitive trusted inputs:
entry scripts, harnesses, test sources/fixtures, build definitions, locks,
workflow/configuration, oracle revisions/binaries and environment. Use
explicit protected paths and digests and, if necessary, a separate pinned
controller-owned harness artifact. Dynamic or unenumerated trusted inputs
must be pinned/isolated or the check is inadmissible as a protected baseline.
An argv array or read-only root checkout alone does not establish trust.

Before independent verification or any candidate push, validate the sanitized
diff and reconstructed tree against protected paths/digests. Construct a
fresh candidate environment using the frozen baseline inputs, read-only
where consumed; verify identities before use. Author-added tests run as
supplemental diagnostics and cannot shadow baseline discovery, scripts,
expected results or runner settings. A necessary change to protected
build/check inputs requires a separately authorized acceptance-change
workflow using the old policy, not an ordinary task. Never overlay away a
forbidden change and then merge it.

During independent verification, untrusted candidate code runs only inside
disposable verification workers.
Trusted launch, timeout, process observation, expected-result evaluation and
artifact ingestion remain outside candidate write access. Candidate stdout,
exit status or files alone do not establish that assertions ran: an in-process
runner may be compromised. F1 requires known-bad/fake-success candidates
that the protected baseline rejects, but finite negative controls alone do not
prove checker integrity. For every mandatory check, enforce the registered
trust assumption and claim scope. When candidate interference could make
the required evidence false, require trusted observation and evaluation
outside the candidate-controlled process, with independently protected
expectations and scoped transport; a black-box oracle is one suitable
method. Use a separate process/container boundary sufficient to protect
observations from the candidate. In-process checks may support only claims
whose stated trust assumptions justify that use; otherwise treat them as
diagnostic or supplementary. Record limitations and reject qualification
where the required independent evidence cannot be established. Verification
is network-disabled by default; explicitly provision scoped service
exceptions. Inability to establish a trustworthy baseline blocks qualification.

### GitHub integration profile

F1 local profile never publishes or merges remotely. F2 begins with an
installation-owned GitHub App, stable repository ID, one protected target
and serialized integration. Grant only exercised permissions: Contents write,
Pull requests write, Checks write for the gate, and required read access for
metadata, CI/checks and effective rules. Read-only Administration permission
may be needed for classic branch protection; no Administration write or bypass.
Read applicable rulesets through effective branch-rule endpoints where
supported. Unknown, unreadable or incompatible effective rules block
automatic integration. Verify actual permissions/behavior on a disposable repo.

Initial unattended profile: PR-only target updates, exclusive normal merge
authority held by the controller-owned integration App, strict up-to-date
protection, required CI, required Rockforge check bound to the expected App,
merge commits, zero required GitHub PR approvals. Direct pushes (including
by the App), other actors' merges, uncontrolled auto-merge/merge queue and
unapproved bypass must be prevented. Protect the owned candidate branch
namespace against other writers as well. Trusted rule administrators and the
installation controlling App credentials are explicit trust assumptions;
coordinate changes to rules or privileges only after stopping and reconciling
integration. Test effective rules and actual API behavior; if the host or
repository cannot enforce this combination without a bypass, the initial
profile is not admissible for unattended integration. The factory may still
produce checked PRs without automatic merge only when the downstream effect
profile admits publication. Independent agent review is mandatory at
the controller gate. If existing policy requires PR approvals, admit only
after a distinct eligible reviewer identity and permissions are provisioned
and demonstrated. Never self-approve or weaken repository rules.
A passing remote check is necessary but does not grant current controller
merge authorization. Cancellation, authority changes and evidence invalidation
must serialize against dispatch; reconcile any already-issued merge and
obsolete gate effect. The final authority and CI identity rules are in
[the design](../DESIGN.md#6-integration-and-evidence).

### Publication and downstream effect profile

Before a remote write that may trigger execution (branch creation/push/update,
PR creation/update, check publication, workflow rerun, merge), require a
frozen installation-approved downstream effect profile for the action and
destination. Register repository identity, effective workflow/configuration
and rule/settings revisions, events/ref filters, triggered workflows and
recursively triggered automation (reusable workflows, webhooks, Apps,
external integrations, deferred jobs, release/deployment automation), pinned
trusted executables, execution identities/permissions, runner isolation,
secrets/credentials, network and destination grants, artifact/cache
readers/writers and bounded billable exposure. Include source and artifact
disclosure to the remote repository and its readers. Use explicit restricted
provisioning, not a general workflow scanner or an assumption that unchanged
workflow files are safe.

Candidate-triggered CI requires disposable isolated runners, no privileged
repository/cloud/deployment credentials, no write-capable repository token
or OIDC identity granting elevated authority, and no access to controller
state, gate credentials, production resources or privileged persistent
runners. Supply only approved read access and explicitly scoped test
resources/egress. Separate candidate caches/artifacts from trusted ones;
candidate outputs are untrusted and cannot flow into privileged automation
without protected provenance and validation. Candidate code and dependencies
remain untrusted even when the triggering workflow is unchanged.

For each triggering action, preflight the effective profile against its
approved snapshot, demonstrate enforcement, reserve downstream exposure and
journal the intent. Unreadable, unknown or excessive authority, changed
settings or uncertain trigger chains block the action, including checked-PR-only
fallback. Coordinate administrator changes with the integration fence;
unexpected changes freeze triggering actions pending reconciliation and
containment. Never weaken checks or permissions to pass preflight.
Release/deploy effects need their own standing grant and demonstrated
restricted profile; default F2 has none. Refuse even an otherwise passing
merge if it would trigger unauthorized deployment/publication. This
precondition complements exact merge authorization and independent review.

Prove on a disposable repository that an unchanged privileged workflow
executing ordinary candidate code causes publication refusal, that candidate
CI cannot acquire privileged credentials or create unauthorized effects, and
that an unauthorized merge-triggered deployment prevents merging. If the
restrictions cannot be demonstrated, the remote action is unsupported.

One owned branch/PR per task execution identity:
`rockforge/<installation-id>/<mission-id>/<task-id>` with Git-ref-safe
encoded components and approved namespace. Persist exact name, repository
ID, task marker, target, intended head and effect key before publication.
Reuse the same PR across repairs via append or normal non-forced update.
After lost responses search by exact owner/head/base and durable marker;
verify ownership and identity. Unexpected changes, collisions or duplicate
identities block rather than overwrite. A terminal reopened task needing a
new PR gets a unique persisted execution suffix; retain old PR/merge and
reconcile before dispatch. No force-push initially. See the
[canonical pipeline](../DESIGN.md#6-integration-and-evidence).

## 5. Evolving a registered project

Ordinary patches may update implementation docs and add tests, but may not
change binding design records. Autonomous recovery and replanning retain all
mandatory obligations, binding architecture and original resource consumption;
a stalled task is not permission to weaken the contract or rewrite the design.
A changed mission, binding design or adjustment bounds, required suite,
protected oracle, workflow, or recipe creates a proposed contract revision.
Changes to prepared design require external owner authorization through
installation policy before execution; an agent conflict report is not authority. It cannot retroactively qualify the patch that changed it. Use the
separate acceptance-change workflow in [the design](../DESIGN.md#4-project-contract-and-authority),
or leave that work blocked while the initial frozen-contract profile applies.

There is no cross-project plugin API in v1. Add a field or adapter only when a
second real project needs it. Rockstream correctness logic stays in Rockstream;
another project supplies its own equivalent acceptance evidence.
