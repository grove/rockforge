# Rockforge design

Status: proposed, 2026-11-29. This document records the initial decisions. It
authorizes no deployment, repository rule change, cloud spend, or public release.

## 1. Mission and scope

Build a reusable software engineering factory whose primary objective is
sustained useful project delivery without a person operating any normal
engineering feedback loop. Given a registered repository, a finite mission,
acceptance criteria, credentials, and resource limits, Rockforge selects and
replans work, makes architectural decisions within the mandate, invokes agents,
checks and integrates changes, repairs regressions, and evaluates completion.
The target is zero required human interventions over long-running missions.
Optional external assessment and steering are strategic inputs, never routine
approvals or prerequisites for continued authorized execution.

The first useful product is **one existing, well-scoped task taken to an
independently checked merge without human intervention**. This is an intermediate
delivery, not a claim that autonomous project planning is solved. The subsequent
goal is a sustained autonomous project loop over a dependency graph, including
bounded investigation of decisions, recovery from stalled progress, qualification
of a named product profile, and eventually controlled improvement of the factory
itself. F1/F2 prove the inner engineering loop; they do not establish the full
autonomy target.

Preparation establishes goals, non-negotiable contracts, and decision procedures.
It need not settle choices whose answers require experiments. A mission names
mandatory outcomes separately from optional improvements; the planner cannot
quietly omit mandatory work to report completion.

### Operating envelope

Start with one operator, one Linux installation, one active project, one coding
worker at a time, GitHub, and pre-provisioned disposable resources. Independent
review and verification use fresh jobs. Later allow up to three non-overlapping
implementation tasks when measurements justify it. No availability promise is
made while the host, GitHub, model service, or required test service is down.

Completion is conditional on available evidence. A failed safety check, missing
partner workload, contradictory requirement, or exhausted budget can stop the
affected mission. First exhaust reasonable authorized alternatives within the
remaining allowance and continue independent work. An unattended system must
be able to finish with an honest blocked result; it cannot guarantee that
arbitrary requirements are satisfiable. A stopped mission does not imply a
failed factory: the service remains able to observe, report, and admit a newly
authorized mission. No new spending or mission may be invented to avoid stopping.

### Explicit non-goals for the first release

- A general workflow language, marketplace, or plugin discovery system.
- Multi-tenant hosting, distributed controllers, Kubernetes, or a web dashboard.
- A permanent organization of chatting agents or an LLM acting as scheduler;
  explicit bounded engineering and oversight roles are introduced incrementally.
- Building a new coding harness, model training, or replacing project CI.
- Arbitrary cloud provisioning, production migrations, automatic public releases,
  or self-upgrading the running controller.
- Requiring Rockstream itself to store factory state.

## 2. Architecture

Use a Python application with a few modules, not a collection of microservices.
The controller is ordinary code. It never executes project code in its own
process or imports Python modules from a candidate checkout.

```mermaid
flowchart TD
    P["Registered mission and operating policy"] --> C["Controller and SQLite state"]
    R["Project repository and GitHub"] --> C
    C --> W["Isolated coding job"]
    W --> A["Candidate commit"]
    A --> V["Fresh verification and review jobs"]
    V --> G["Deterministic acceptance gate"]
    G -->|repair| C
    G -->|eligible| I["Protected GitHub integration"]
    I --> Q["Post-merge checks and qualification"]
    Q -->|next work or regression| C
```

| Part | Responsibility |
| --- | --- |
| Controller | Reconciliation, task transitions, scheduling, budgets, bounded retries, and agent invocation |
| State store | Task records, attempts, effect intents, evidence references, reservations, and transition history |
| Agent adapter | Start, observe, cancel, and collect a bounded agent job; normalize its structured result |
| Worker launcher | Disposable workspace, resource limits, network policy, and process cleanup |
| GitHub adapter | Read project state; publish branches and PRs; inspect checks; merge and reconcile results |
| Acceptance gate | Evaluate current policy, independent results, review, and exact candidate identity |

These are module boundaries. The acceptance gate runs in trusted controller code;
it is not another reasoning agent. Privileged operations are reachable only from
validated state transitions. This initial controller is trusted, pinned code.
The separate authority boundary needed for automatic upgrades is deferred to
F5, as described in section 10.

SQLite is authoritative for execution. Git is authoritative for source. GitHub
is authoritative for its PR and merge outcomes. Issues are a readable work queue
and progress projection, not a lock manager; labels and comments cannot grant
authority. Evidence lives in controller-owned files referenced by digest. This
separation prevents competing sources of task ownership.

### Nested feedback loops

Use one authoritative controller and durable state, not four schedulers or
permanent agent identities. The following logical loops operate at different
timescales:

| Loop | Trigger and responsibility |
| --- | --- |
| Operational | Continuously reconcile jobs, deadlines, budgets and external effects; supervise and recover the service |
| Engineering | Advance eligible tasks through implementation, independent checks, repair, review, integration and observation |
| Project | On verified progress, regressions or a stall, update the dependency frontier, investigate decisions, reconsider implementation strategies and qualify outcomes |
| Strategic | Publish periodic/milestone checkpoint evidence; apply only authenticated, authorized steering changes at a safe revision boundary |

The project and strategic loops are added at F3. Operational recovery starts
at F1 and is exercised in every later gate. The absence of external checkpoint
feedback is never a reason to leave eligible work undispatched. Every wait must
have a reason, deadline and reconciliation or terminal action. Agents are
disposable bounded jobs; durable project state, not a continuously running
conversation, carries continuity.

### Agent roles and mission oversight

The project loop is not just a planner issuing implementation tasks. Give
agents distinct responsibilities, perspectives and decision scopes so that
locally successful work cannot silently derail the overall mission. These are
logical roles invoked as bounded jobs using the existing adapter, not
persistent agent processes, human positions, or independent workflow engines.
One model can serve multiple roles in separate invocations; independence
requirements apply to the work being judged, not the number of providers.

| Role | Responsibility and scope | Durable output |
| --- | --- | --- |
| Project director | Steward the registered mission; assess whole-project progress, prioritize outcomes and tradeoffs within the mandate, request replanning, investigation or containment | Evidence-linked direction, priority proposals, risk and progress assessment |
| Architect | Preserve cross-cutting invariants, interface coherence and long-term technical quality; evaluate permitted architectural alternatives | Decision and experiment proposals, invariant/impact findings |
| Planner | Translate direction into a small dependency frontier; protect requirement coverage and critical-path delivery | Versioned task graph and rationale |
| Implementer | Produce a candidate for a bounded task; report limitations and diagnostic evidence | Candidate commit and attempt result |
| Verification specialist | Seek independent counterexamples, strengthen qualification coverage and propose checks; cannot certify its own candidate or replace the protected baseline | Test/experiment proposals, reproducible counterexamples, coverage findings |
| Code reviewer | Independently assess a candidate against contracts and collected evidence | Candidate-bound findings and verdict |
| Mission assurance | Independently challenge the director's direction, plan, cumulative design and capability claims against the original mission and observed evidence | Mission-level findings, coverage verdict, recommended corrections or bounded containment |
| Recovery specialist | Investigate recurring failures or stalls; propose a distinct recovery strategy or experiment | Root-cause hypotheses, counterexamples and bounded recovery proposals |

The controller and protected verification harness are trusted deterministic
components, not agent roles. The director can steer work within the authorized
mission, but neither seniority nor an agent's verdict grants merge permission,
additional resources, changed requirements or release authority. Every task,
decision, priority change, and containment action is validated against the
current policy and persisted by the controller. The architect and planner
can propose alternatives; they cannot override a binding invariant. The
verification specialist can propose new tests, but the harness independently
executes protected checks and records observed results.

F1 uses an implementer and independent test execution; F2 adds independent
code review. At F3 start with a director/planner invocation, an architect or
recovery invocation when justified, and a separate mission-assurance
invocation. Separate the remaining roles when the workload or a measured
failure justifies it. Combine compatible proposal responsibilities only;
an agent cannot independently assure the plan, decision, or candidate it
authored. Role instructions are controller-owned, pinned and versioned;
the controller assigns each job the minimum tools and evidence access needed.
No new model provider or framework is a prerequisite.

#### Steering and independent challenge

A director evaluates the whole mission at admission and meaningful progress
events, and on a persisted bounded cadence if no progress event arrives.
Use a shared requirement/evidence map, accepted capabilities, architectural
decisions, costs, unresolved findings and critical path, not counts of open or
closed issues. Trigger independent mission assurance before adopting a new
mission plan or material architectural decision, at milestone/qualification
boundaries, on relevant regression or stall signals, and at a bounded
periodic interval. Reserve capacity for oversight and recovery so continuous
implementation cannot starve them. Reviews have deadlines and budgets; they
are not a reason to wait for external feedback or stop unrelated work.

Look explicitly for local optimization at the expense of the mission:
unmapped mandatory outcomes, repeated low-value work while critical
dependencies stall, growing architectural debt, acceptance gaps, scope creep,
disproportionate factory work, and apparently green components that fail a
combined public path. Include alternative explanations and missing evidence.
Mission assurance reads the original mandate and independently collected
evidence, not only the director's summary. Findings name the affected
requirement, supporting evidence, severity, and proposed next action.

Resolve disagreements by a predeclared policy, not unrestricted agent debate
or managerial override. Ordinary priority alternatives can be ranked by the
director within the mandate. For evidence or invariant disputes, seek a
bounded independent check, experiment or adjudication against the binding
contract. A material supported finding or unresolved required review blocks
only the affected admission, integration or promotion according to the
registered risk policy; unrelated eligible work continues. Rejected and
superseded proposals retain their rationale. Neither an author nor the
director may waive a required independent finding. Exhausted budgets or
irreconcilable mandatory constraints lead to a truthful blocker; no fabricated
consensus or endless escalation.

The director is accountable for a coherent direction, and mission assurance
is accountable for challenging it. Neither is a trusted authority. The
controller records role, invocation and snapshot identities, validated
proposals, findings, outcomes and follow-up work; stale outputs cannot
steer a revised mission. Cross-role coordination uses these durable records,
not direct messages as the source of truth. Qualify the arrangement by
whether independent challenge detects and corrects injected drift while
useful delivery continues, not by the number of agents or reviews.

## 3. Technology decisions

| Decision | Initial choice and reason | Revisit when |
| --- | --- | --- |
| Language | Python, with typed records and explicit validation at boundaries | Profiling or deployment requirements show a concrete limitation |
| Durable execution | SQLite transactions, effect journal, a single controller, and an OS service supervisor | Multiple active hosts, durable timers at substantial scale, or failover become required |
| Coding agent | Pinned Codex CLI using noninteractive execution and structured output | Another adapter measurably improves acceptance quality or cost |
| Agent framework | No mandatory framework dependency | A bounded Microsoft Agent Framework integration removes real application code or provides needed provider/session capabilities |
| Work tracking | GitHub issues/PRs plus local execution state; polling initially | Polling latency or rate limits justify webhooks |
| Workers | Rootless disposable containers on dedicated Linux compute for the initial single-operator profile | Untrusted tenants or workloads require stronger VM isolation |
| Configuration | Small versioned TOML project file plus referenced Markdown and test commands | A concrete second project needs an extension |
| Observability | Structured events, persisted attempts, costs, and a status CLI | Operational evidence justifies an additional telemetry backend |

### Microsoft Agent Framework, Durable Task, and Symphony

Microsoft Agent Framework provides agent and explicit workflow building blocks,
including checkpointing. It is a valid candidate; however, a second workflow
engine would not remove the need to define Rockforge's task, evidence, merge,
budget, and authority contracts. Keep one owner of task state. If adopted, MAF
initially lives inside the agent adapter for planning/review calls, not around a
duplicate scheduler. See the [primary references](docs/references.md).

Durable Task or Temporal becomes attractive when process distribution and
durable orchestration are actual requirements. Neither makes GitHub writes or
cloud operations exactly-once. The first version still needs their reconciliation
logic, so starting with a single-host journal avoids two persistence systems and
additional deployment services. Do not use an in-memory emulator as production
durability.

Use [Symphony](docs/references.md#coding-agent-orchestration) as a reference for
dispatch, bounded concurrency, workspaces, and reconciliation. Do not run both a
Symphony scheduler and a Rockforge scheduler over the same tasks. No upstream
framework alone supplies the project-specific definition of done.

Before introducing MAF, compare its adapter with the existing one on the same
small planning/review workload: structured output validity, cancellation,
restart behavior, dependency/deployment cost, and required custom code. Record
the package versions and evidence. A second provider is not needed merely to
prove that an interface could support one.

## 4. Project contract and authority

A project supplies its mission and authoritative documents, a test entry point,
milestone criteria, and decision boundaries. The [project contract](docs/project-contract.md)
defines the initial format. Rockforge loads a frozen revision at registration;
a candidate cannot change its own governing recipe during evaluation.

The operator separately provisions a small installation policy outside worker
access: registered repository ID, allowed target and branch namespace, approved
worker image, permitted tools and network destinations, credential handles,
resource ceilings, immutable requirements, protected acceptance inputs, and
permitted external actions. Effective authority is the intersection of that
policy, the registered project contract, and the task. Repository settings can
request less authority; they cannot grant more.

For a mission with automatic integration, permissions and branch rules must be
configured before it starts. Otherwise it can produce checked PRs but must report
that integration is blocked. There is no implicit human-approval stage inside
an authorized unattended mission. Operations outside the envelope become explicit
blockers; unrelated permitted work can continue.

Keep the registered acceptance recipe, oracle revisions, and minimum suites
read-only for ordinary tasks. Tests added by an author are useful additional
coverage, but cannot replace that baseline. Modifying a test runner, model,
oracle, dependency lock, build script, workflow, or contract may change the risk
even when production code is untouched. Unknown impact broadens checks.

Acceptance tooling must still evolve. A separate acceptance-change task runs the
old protected suite plus new independently reviewed controls, preserves historical
counterexamples, and activates a new version only for later candidates. Removing
requirements or broadening authority is outside the initial autonomous policy.
A higher-risk classifier can escalate checks; an agent cannot exempt its own
change. Initial mission-wide policy remains frozen until the bounded policy
update path is implemented and qualified.

### Project constitution and delegated decisions

Treat the constitution as a compact, versioned registration record that
classifies the project's existing authoritative requirements and decisions,
not another independently maintained roadmap. A mandate must distinguish what
the factory must achieve from what it is free to change to achieve it. Every
material objective, constraint and decision has a source, revision, authority,
and evidence/decision procedure. In the event of conflict, the most restrictive
applicable grant wins; ambiguous authority is not inferred from agent text.

| Layer | Authority and permitted evolution |
| --- | --- |
| Mission and mandatory outcomes | External mission owner under installation policy; agents cannot redefine success or omit an outcome |
| Non-negotiable guarantees and acceptance floor | Frozen project contract and protected evidence; any authorized evolution preserves the original guarantees and old-policy checks |
| Operating constraints | Installation-controlled security, resource, destination and tool permissions; agents cannot broaden these |
| Delegated product targets | Director may choose within explicitly registered ranges/tradeoffs and decision criteria; changes preserve mandatory outcomes and requalify affected claims |
| Architecture | Architect/director may choose or replace implementation strategies within delegated decision scope, after independent evidence and review |
| Roadmap and resource allocation | Director/planner may reorder, decompose or retire optional work within the approved envelope; obligations and spend history persist |
| Implementation | Workers propose bounded changes subject to the registered contracts and acceptance gate |

A target marked mandatory is not adjustable merely because it is numerical.
Do not infer which layer a statement belongs to from the document heading or
a model's interpretation. In F1, registration validates a small prepared
mapping of mandatory outcomes, invariants and permitted scope against policy;
unknown or conflicting classification blocks the affected admission. F3 adds
typed, revision-bound proposals for delegated choices and plan/architecture
changes. Each approved change records the reason, old and new decisions,
effect on requirements, migration or rollback implications, affected evidence,
and the independent check required by its risk. No retroactive reclassification
of failed criteria, relaxation of a non-negotiable guarantee, or authority
increase is permitted through this route.

The goal is autonomy to abandon a failed approach, including substantial sunk
work, rather than autonomy to change the rules when an approach fails.
If all authorized alternatives fail, retain the evidence and report the real
constraint conflict; an optional external checkpoint may surface it but does
not become a routine approval step. Only an authorized external revision may
alter the protected mission or operating envelope.

## 5. Task records and lifecycle

A task is a small behavior change or experiment linked to a mission requirement.
It records: stable ID, dependencies, in/out of scope, contract references,
acceptance cases, affected interfaces, risk, required suites, allowed files or
ownership scope, attempt limits, and cost reservation. Large tasks are split
before execution. File scopes help avoid conflicts; they are not a proof that
two changes are semantically independent.

Use these task states:

```mermaid
stateDiagram-v2
    [*] --> ready
    ready --> running
    running --> checking
    checking --> repairing: failure within attempt budget
    repairing --> running
    checking --> integrating: independent acceptance
    integrating --> observing: merge confirmed
    observing --> done: required post-merge checks pass
    observing --> blocked: regression and containment task
    integrating --> checking: candidate becomes stale
    running --> blocked: attempts or prerequisites exhausted
    checking --> blocked: unresolved contract or evidence gap
    ready --> cancelled
```

An active attempt also records a finer phase, heartbeat, worker identity, and
generation. Every active phase and external wait has a persisted deadline within
the task and mission allowance. Expiry stops new dependent actions and records
a blocker. An ambiguous external operation remains pending in the effect
journal even if its task becomes blocked; an agent cannot declare it successful.

Cancellation first records a stop request and suppresses new work. Mark the task
`cancelled` only after worker termination and in-flight effects are reconciled.
If observation is unavailable past the deadline, report `blocked` with
cancellation pending and retain the effect identities. A late confirmed merge
remains an observed merge; cancellation never implies that an issued write failed.

### One task through the system

1. **Admit.** Validate dependencies and policy, reserve capacity and budget, and
   atomically claim the task in SQLite. Snapshot the target SHA and contract
   revision. Ignore arbitrary instructions to change policy in issue text.
2. **Implement.** Launch a clean branch/workspace with the relevant contract,
   current code, previous counterexample, and standard test instructions. Run
   the coding agent within a timeout. It returns a candidate, a concise summary,
   and diagnostic results; it has no merge credential.
3. **Verify.** Export a bounded diff/commit, validate changed paths, and build a
   fresh candidate checkout. Trusted harnesses run the registered suites in an
   isolated job. Collect actual exit status and artifacts outside worker control.
4. **Review.** A separate agent invocation sees the diff, contracts, and collected
   evidence, without the author's conversational history. It produces structured
   findings and a verdict. Blocking findings must be closed by the independent
   reviewer or a predeclared deterministic resolution rule; the author's own
   explanation cannot close them. In v1, any head, base, or governing policy
   revision change invalidates the review and requires a fresh one.
5. **Repair or integrate.** Send reproducible failures to a bounded repair attempt.
   If eligible, the controller publishes/updates the PR and follows the exact
   integration procedure below. CI and review limits depend on risk.
6. **Observe.** Verify the actual resulting revision, run the required smoke or
   post-merge checks, then mark work complete and unlock dependencies. Deep
   campaigns may continue; they do not retroactively disappear when a task closes.

The first implementation uses one repair budget, for example three total coding
attempts per task, configurable downward or within the installation ceiling.
Replanning does not reset the parent mission's attempt or spend budget. No
unbounded agent debate or recursive creation of retry tasks is permitted.

### Risk and independence

| Change | Acceptance |
| --- | --- |
| Ordinary implementation under a stable contract | Registered checks, one independent review, and post-merge observation |
| Persistence, concurrency, auth, formats, or acceptance infrastructure | Contract-specific failure/negative-control tests and an additional domain review when boundaries cross |
| New invariant, broader permissions, unsupported release destination | Block unless explicitly covered by the mission's standing decision policy |

Different sessions or model families do not guarantee independent reasoning.
Deterministic oracles, negative controls, clean test environments, and evidence
collected by the harness supply additional independence. The factory records
which methods actually applied; it does not label every accepted patch proved
correct.

## 6. Integration and evidence

Bind evidence to repository identity, task/attempt, base and head SHAs, candidate
tree, policy and contract digests, runner image, tool/model versions, suite and
oracle identities, commands, observed results, and artifact hashes. Reviews name
the same candidate. An author-written JSON claim is not an observed test result.
Hashing supports identity; it does not prove the evidence is true.

Start with serialized integration; do not require GitHub's merge queue product.
Before enabling unattended merges, preflight the actual repository rules and
prove their enforcement with negative tests. Require a protected target, strict
up-to-date checks, no bypass used by Rockforge, and a stable acceptance check
whose expected source is the Rockforge GitHub App. Existing required reviews and
checks still apply; configure compatible bot identities or report a blocker.

1. Bring the isolated PR branch up to current target `B`, producing head `H`
   that contains `B`. Use a normal update or a new task branch; do not force-push
   someone else's work. Conflicts go back to implementation and review.
2. Verify `H` and its tree against the pinned policy. Check actual expected jobs;
   missing, cancelled, or timed-out checks fail acceptance. A skipped job is not
   evidence. `not_applicable` requires an approved scope rule and explicit reason.
3. Recheck head, target, branch rules, and review. Emit the trusted gate result
   for this candidate and request a merge with expected head SHA `H`. Initial
   support uses a merge commit and strict up-to-date protection; other strategies
   need their own integration tests.
4. Reconcile GitHub's actual outcome. The merge API's head guard does not guard
   the base, so the strict rule and single integration owner are necessary; a
   local base check alone leaves a race. A changed base requires revalidation.
5. Fetch the merged commit, verify its ancestry and tree against the accepted
   candidate, bind follow-up evidence to that commit, and perform observation.
   An accepted/enqueued API request is not a completed merge. On an ambiguous
   response, inspect the PR and target instead of merging again blindly.

GitHub can accept skipped/neutral status conclusions under some check rules.
Rockforge's aggregate acceptance check is deliberately stricter and also checks
the source, revision, and expected job set. Its credential never enters project
CI. See [GitHub references](docs/references.md#github-integration).

A reproducible post-merge regression freezes affected integration/promotion and
creates a priority repair or revert task, with a minimized input where possible.
Reverts are checked against current main and dependent changes. Never reset a
shared branch or automatically roll back durable production data as though a
code revert were sufficient. Known-good build artifacts remain available.

### Verification assurance

Independent test execution proves that a registered check ran; it does not
prove that the check is adequate. The verification specialist proposes stronger
tests and counterexamples. Add an independent verification-assurance function
to challenge the checkers themselves, the sufficiency of the acceptance map,
and correlations between implementation and oracle. Initially this is an
independent review task and deterministic negative-control harness, not another
permanent agent or framework. F1/F2 test known bad candidates and the protected
gate; F3 extends coverage to interacting features, invariants and evolving
acceptance criteria.

For high-risk capabilities, use complementary methods as applicable:
independent reference oracles, property/differential tests, targeted
mutation/negative controls, failure injection, and combined public-path checks.
Define expected detection and admissible applicability before evaluation.
Record escapes, false alarms and limitations; do not use raw coverage or
mutation score as a substitute for semantic correctness.

Where justified, a trusted harness keeps additional qualification fixtures,
seeds and expected outcomes outside the candidate and author-readable
workspace until evaluation. Bind their identities and runner to the evidence;
do not give workers authority to select, delete or rewrite them. A failed
case must provide enough reproducible diagnostic evidence for repair. Promote
revealed counterexamples into retained regression fixtures and keep fresh
independent challenge cases for later qualification. No secret or hidden test
is the sole specification of a mandatory behavior: the public contract and
acceptance rules remain known. Do not rely on obscurity as the security
boundary, or claim a case remains held out after exposing it.

Review new or changed checkers against known-good and known-bad candidates
using the old protected acceptance process. An oracle author cannot be its
sole assurance reviewer; failing required controls prevent affected promotion.
If an accepted change is later found to violate an obligation, preserve the
failure evidence, invalidate affected qualifications, contain the affected
integration/promotion path, and admit repair or revert work. Verification
assurance cannot grant permission to weaken requirements or certify itself.

## 7. Recovery, scheduling, and budgets

### Durable state without a workflow platform

Use ordinary relational tables for projects, tasks/dependencies, attempts,
effects, evidence, and reservations, with an append-only transition log for
diagnosis. This is not event sourcing. SQLite transactions atomically update
ownership and reserve capacity. Run with durable synchronization on a supported
local filesystem, never a shared network filesystem; use SQLite's supported
backup procedure and retain off-host backups plus evidence.

An OS singleton lock prevents two controllers using the same state directory.
Each task claim has a monotonically increasing generation. Worker results are
accepted only for the current generation. On restart, reconcile worker process
groups/containers and external effects before dispatch. An expired heartbeat is
not proof a worker is dead: stop it, establish termination, or quarantine the
task. Restoring state on another host requires fencing the old installation;
automatic multi-host failover is not supported initially.

A restored backup can predate completed external actions and spending. Restore
therefore starts in reconciliation-only mode: discover owned remote branches,
PRs, merges, and jobs since the snapshot, and reconstruct consumption from the
available records. Do not simply retry the tasks present in the backup. Unknown
consumption retains a conservative reservation; if ownership, effects, or budget
cannot be reconstructed safely, block dispatch instead of resetting history.

Before an external write, commit an effect intent with a stable operation key.
Then perform the operation and persist its observed identity/result. Use stable
branch names, task markers, and provider idempotency keys where supported.
After failure between these steps, look up the existing branch, PR, workflow,
resource, or merge. GitHub does not provide an exactly-once transaction spanning
these operations; ambiguous outcomes can require a blocked state. SQLite and
GitHub never participate in one atomic transaction.

Infrastructure failures receive a small bounded retry with backoff; assertion
failures require a new candidate or a diagnosed harness repair. Preserve all
attempts. Agent approval prompts or unsupported tools terminate the attempt as
a capability blocker; unattended mode never means disabling the sandbox.

### Progress detection and autonomous recovery

Safety and liveness are separate obligations. Detect stalls from persisted
observations: expired phases, repeated equivalent failures, tasks repeatedly
reopened without new evidence, and lack of useful accepted progress while work
is eligible. A heartbeat or agent activity is not progress. An external
supervisor detects controller failure or a wedged controller and restarts the
pinned service; reconciliation precedes renewed dispatch.

F1/F2 implement bounded restart, diagnosis, repair and honest blocked outcomes.
F3 extends this to project-level recovery. Record the failed obligation,
observed evidence, failure class, attempted remedies, remaining allowance and
next eligible recovery action. Use a bounded escalation ladder, skipping
inapplicable steps with a reason:

1. Reconcile external state, distinguish infrastructure from semantic failure,
   and reproduce/minimize the counterexample.
2. Try a targeted repair with the counterexample and prior attempts.
3. Try a materially different implementation or a permitted tool/approach.
4. Decompose the task or replan its dependency frontier while preserving all
   mandatory requirements and historical evidence.
5. Investigate a permitted architectural alternative using frozen experiment
   criteria; if the scope or authority would have to change, record a blocker.

Do not repeatedly retry the same failure signature without new evidence or a
justified change in strategy. A recovery reservation comes from the original
mission envelope; escalation and replanning cannot reset task or mission
limits. Keep cleanup and verification capacity available. Temporary external
unavailability may enter a persisted, deadline-bounded wait with backoff and
reconciliation on relevant observations. Independent work continues. If no
authorized action or bounded wait can advance a mandatory obligation, finish
with an explicit terminal outcome rather than loop indefinitely or demand a
human decision. A newly authorized mission can use the retained history.

### Capacity and cost

Reserve CPU/memory/time and model-call allowance before starting work. Cap
concurrency, attempt duration, context/output size where supported, artifacts,
and repair attempts. Release or reconcile reservations after actual termination.
Keep capacity for verification and cleanup so a full coding queue cannot prevent
acceptance or reclaiming disposable resources.

Record model usage, CI time, and provisioned resource consumption. A CLI's final
usage report and a cloud billing alert are not a hard dollar limit. The first
adapter must state its metering gaps and the authorized maximum in-flight
exposure. A strict monetary envelope requires provider-side limits or a metered
gateway that refuses calls before exceeding the reservation; if that cannot be
enforced, strict-budget missions do not start. Runtime and job-count limits are
still enforced locally. Pricing assumptions are versioned, and missing usage
does not become zero cost.

Budget exhaustion stops new work and invokes bounded shutdown/cleanup from a
reserved allowance. It never deletes authoritative user data or the only copy
of evidence to save money. Persistent infrastructure, credential expiry, and
provider outages have explicit blocked or degraded states.

### Adaptive resource allocation

F1/F2 use simple admission limits and explicit verification, cleanup and
recovery reserves. At F3, the director proposes a bounded allocation across
delivery, verification/assurance, research, technical debt and recovery.
The controller enforces mission-wide ceilings, remaining commitments,
protected minimum reserves, and per-attempt limits independently of that
proposal. No fixed percentage split is required. Reallocate on observed
critical-path risk, cost per accepted outcome, uncertainty reduced by an
experiment, regression debt, and diminishing returns; do not maximize token
use, issue closures, or short-term PR throughput. A plan records opportunity
cost, the expected improvement and when to reconsider. Track factory work
separately from product delivery; stop discretionary work before starving
mandatory verification or recovery.

Revisit unsuccessful research or optimizations against the same decision
criteria and remaining budget. A promising hypothesis is not an unlimited
spending grant. If useful work is no longer feasible within the envelope,
stop honestly rather than generate low-value tasks to maintain apparent
activity.

### Operational continuity and incidents

Provision an explicit recovery envelope before unattended execution: supported
credential lifetimes and renewal path, disk/artifact/backup capacity, pinned
tool/dependency availability, health deadlines, provider retry and fallback
rules, and resources for reconciliation and cleanup. F1/F2 exercise bounded
local health checks, storage-pressure refusal, expiry, and restart; use
short-lived GitHub App credentials renewed outside workers and provider
credentials renewed only through an authorized mechanism. Verify effective
scope after renewal. Never let a worker obtain the renewal root or invent a
credential when rotation fails.

A trusted supervisor or controller health path observes stalled jobs, failed
backups, disk/resource pressure, unavailable services, suspect credentials
and integrity violations. Apply bounded retries or authorized fallback,
quarantine affected workers/artifacts, stop affected privileged dispatch,
reconcile unknown effects, preserve evidence and emit a redacted incident
record. Re-admit work only after the affected trust boundary is re-established
and necessary checks rerun. Do not automatically erase evidence, broaden
permissions or expose secrets to diagnose an incident. A suspected compromise
of the root authority must fail closed and requires an independently trusted
recovery path; it is not a normal autonomous code repair.

By F4, exercise replacement-host restore, fencing of the old installation,
backup/evidence integrity and reconstruction of post-snapshot effects and
spend, plus dependency/toolchain availability and supported credential renewal.
Automatic replacement requires independently provisioned compute and recovery
authority; F4 does not require distributed scheduling or automatic failover.
Losing every authorized provider, credential, or recovery resource is a real
external boundary. Record whether a failure was autonomously recovered,
correctly contained or dependent on external authority, rather than calling
all safe stops availability successes.

## 8. Isolation and credentials

The controller and its state/credential directory are outside all job mounts.
Workers get a task checkout, a pinned tool image, bounded temporary storage, and
only the test resources needed for that task. Worktrees isolate edits; containers
or VMs provide the process boundary. No host Docker socket, privileged container,
host home directory, production credential, signing key, or GitHub write token
is available to project code. The controller publishes validated commits itself.

Use a scoped GitHub App held by the controller for content/PR writes and the gate
check, without administration or branch-rule bypass. Its security assumes trusted
controller code; separate credentials/processes can reduce that trust later.
Grant only the API permissions actually exercised. F2 must demonstrate on the
real repository that a worker cannot forge the gate or merge its own change.

Coding agents need model access. Use a dedicated restricted credential or a
bounded proxy; do not mount the operator's general account configuration. Treat
any credential visible to a job as potentially exposed within that job and bound
its scope, lifetime, and spend. Verification jobs need no model credential.
Use per-project allowlisted egress and read-only dependency caches; untrusted
jobs cannot populate trusted executable caches. Private source leaves the worker
only through registered model/test destinations. Pin supported worker images,
lockfiles and executable dependency sources; changes to a dependency, toolchain,
CI runner or model configuration are scoped changes that require impact review
and affected rechecks. Validate integrity of retained artifacts on reuse. Keep
credentials and sensitive source out of checkpoint/incident summaries and
restrict evidence access and retention to the registered policy.

All issue bodies, source files, dependency logs, and model outputs are untrusted.
Use argument arrays for subprocesses, never interpolate issue text into shell
commands; validate paths and extracted artifacts against traversal and symlinks.
Prompt-injection resistance comes from capability boundaries as well as clear
instructions. A model review alone does not enforce security.

The initial container profile shares a host kernel and is not advertised as
hostile multi-tenant isolation. Use dedicated compute and upgrade to disposable
VMs before accepting that threat model. Do not execute arbitrary public PR code
on a persistent privileged runner. Registered project CI is unprivileged; any
cloud qualification runs in a separate scoped environment with cleanup limits.

## 9. Planning, decisions, and qualification

Add planning after the task loop is proven. The planner proposes a small ready
frontier of tasks from unmet mission requirements. It does not generate hundreds
of speculative issues. The controller checks schema, dependency acyclicity,
scope, budget, and duplicate identities; an independent planning review checks
coverage and whether acceptance matches the requirement. Semantic correctness
of a plan is not something schema validation can prove.

Accepted plans bind task IDs to requirement IDs. Split tasks retain the parent's
unmet obligations. Completed issues and a green dashboard cannot satisfy a
missing capability test. Replan on new evidence, not on a timer that repeatedly
rewrites the roadmap. Prioritize regressions, finishing work, and unblocking the
critical path before creating more parallel work.

Architectural decisions use a bounded experiment record: question, invariant
constraints, permitted alternatives, frozen criteria, resource limit, independent
observations, verdict, and chosen consequence. If no alternative qualifies, block
the affected dependency or use an explicitly authorized fallback. Agents may
choose implementation details and preauthorized alternatives. They cannot
relax a product promise, invent a business result, or raise their authority.

For material uncertainty, prefer competing hypotheses and small disposable
experiments to open-ended architecture debate. Register common criteria,
invariants, baseline, maximum cost/duration and a stop/selection rule before
running alternatives. Separate proponents and independent evaluation where
the risk warrants it; they may run serially on the same infrastructure.
Use comparable workloads, resource accounting and negative controls. Include
the incumbent, a simpler option or doing nothing when meaningful. Compare
correctness first, then lifetime implementation, operation and verification
cost, and predeclared product targets. An inconclusive result is not a pass;
choose only a qualifying option or an explicitly permitted fallback. Record
why alternatives were rejected and what new evidence would justify revisiting
them. Merge only the selected implementation through normal qualification;
do not leave abandoned experimental paths in production by default.

Bound research by the value of the decision to the mission. Do not require
multiple prototypes for routine changes, or choose a complex alternative
because an agent invested more effort in it.

Qualification evaluates a named capability/profile at a pinned commit, binary,
configuration, and environment. Project-owned commands emit evidence through
the registered harness. Outcomes distinguish pass, fail, missing, stale, and
not-applicable with a contract reason. Combined features need their combined
public-path checks where the project requires them. A new candidate invalidates
affected evidence; conservative reruns are the initial reuse policy.

Merging, qualification, publication, and deployment are different transitions.
F2 only integrates source. Later publication needs a standing grant for the named
destination, exact-candidate criteria, and a protected publisher. Mission success
is evaluated by the controller over mandatory requirements and evidence, not by
an agent declaring the project finished.

### Durable engineering knowledge and cumulative review

The project repository remains authoritative for requirements, architecture,
decision records and code. The controller stores versioned execution records
and evidence references, not a competing specification or an agent transcript
as the source of truth. At F3, add a small structured handoff assembled from
these authorities: requirement/evidence coverage, accepted and rejected
decisions, current invariants, known counterexamples, unresolved findings,
technical debt, and recovery history. Each material claim has a stable identity, category (observation, decision,
hypothesis, rejected approach, open question), source revision/evidence,
status (supported, unresolved, contradicted, stale or superseded), applicability
and invalidation/revisit trigger. Preserve the historical record and explicit
supersession links when updating conclusions. Resolve conflicting supported
claims by inspecting provenance and obtaining independent evidence; mark
uncertainty rather than silently picking the newest summary. Agent summaries
are proposals, not facts or authority. Assemble task- and role-specific
handoffs from the current obligations, relevant decisions and counterexamples;
compact views, not the underlying evidence. If material claims cannot be
reconstructed, refresh or block the affected decision. Keep records bounded,
searchable and reproducible from retained source and evidence. No vector
database or new knowledge platform is required.

Run bounded cross-task architecture, integration and independent mission-assurance
reviews at selected
milestones, on relevant invariant changes, and when progress or verification
trends indicate deterioration. Check combined public paths, protected
invariants, coupling, accumulated technical debt, regression history and
coverage gaps, not merely per-PR correctness. Record findings with evidence;
admit corrective work using the normal task policy and preserve mandatory
requirements. Review cannot authorize weaker acceptance or evade an unresolved
blocking finding. A fresh agent must be able to resume meaningful work from
the durable handoff without the previous agent's conversation.

### Optional external checkpoints and steering

At a predeclared cadence or milestone, publish an immutable checkpoint report
bound to the current mission, policy, and source/evidence revisions. It includes
requirement progress, a demonstrable candidate/profile where available,
qualification and missing evidence, architectural decisions and alternatives,
recovery history, risks/technical debt, expenditure, useful throughput and the
next plan. Reports are projections of observed state; failures to publish or
receive feedback do not block unrelated work. A checkpoint is not a state
transition requiring approval. Without feedback, continue under the incumbent
mandate; if the mission is already terminal, remain available for new authority.

External parties (including AI-assisted reviewers) may inspect a checkpoint or
submit steering through an authenticated operator-controlled interface. A
steering proposal names its base mission/policy revision, desired priority,
scope or constraint changes, rationale and authorization. Ordinary comments,
agent output and checkpoint reports cannot grant authority. Apply an authorized
change at a reconciled boundary, recording the previous revision, new revision,
affected work, evidence invalidation and remaining resources. Reject stale or
unauthorized changes; pause/cancel only on an explicit valid instruction or
existing safety rule, not silence. Changes to immutable requirements, spending
ceilings or external permissions require a separate installation-authorized
revision; already-spent resources and evidence history remain. External
steering never manufactures missing evidence or retroactively qualifies work.

Mission outcomes follow four rules:

- `completed` requires valid evidence for every mandatory requirement.
- A blocked task leaves independent authorized work eligible to run.
- `blocked` applies when mandatory obligations remain and no executable work or
  bounded wait can advance them. The result names missing evidence or authority.
- Budget exhaustion and cancellation stop new dispatch. Cancellation follows the
  in-flight reconciliation rule above. Reopening work preserves its attempts
  and consumption unless a separately authorized new allowance is registered.

For Rockstream, SQL equivalence, Quint models, real-storage crash tests, resource
limits, and workload economics remain in Rockstream's own contract. A missing
Azure environment blocks relevant storage qualification; unavailable real
partner workloads block the corresponding production claim. Synthetic runs can
inform development without substituting for those obligations.

### Role and model lifecycle

Initially use one pinned adapter and an approved model configuration. Record
the observable model identifier, provider, CLI/adapter version, settings, role
instruction version and tool/permission profile for every invocation. Provider
aliases or unavailable underlying revision IDs are metering/reproducibility
limitations, not a guarantee of immutability. Treat a detected or suspected
behavior change as a reason to run targeted evaluations and suspend affected
high-risk use if qualification can no longer be established.

At F3/F4 use the organizational evaluation fixtures and retained real failures
to compare role configurations on the same bounded workload: valid structured
output, useful accepted outcomes, false acceptance/rejection, missed
counterexamples, drift correction, recovery, time and total cost including
retries and supervision. Score roles on their responsibilities, not output
length or apparent confidence. Use independent evaluator cases and preserve
the incumbent baseline; account for stochastic variation with repeated runs
where decision risk warrants it. A model or prompt improvement on one role
does not establish fitness for another. Keep an approved incumbent or explicitly
qualified fallback; absent one, safely stop affected work.

Changing an active role instruction, model/provider, tool permissions or
organizational policy is a versioned change. Installation policy owns the
allowlist and credentials; workers cannot select arbitrary providers, disclose
project data to new destinations, or install unqualified models. Initially
activate changes through the existing trusted provisioning/change process.
F5 may autonomously propose, test, shadow/canary and activate changes only
within an explicitly delegated scope and through the same protected
qualification and rollback boundary as controller upgrades. Recheck affected
acceptance and autonomy claims; do not automatically inherit a predecessor's
qualification. Prefer the simplest configuration with demonstrated sufficient
quality and cost, not the most expensive model for every role.

## 10. Self-hosting and operational handoff

Rockforge may use its normal task loop to develop Rockforge as soon as it can
produce checked PRs. Sustained autonomy requires the ability to improve its own
planning, verification, context handoff, recovery and execution based on
observed failures and delivery metrics. Propose bounded improvement tasks with
predeclared baselines, negative controls and outcome measures. This includes
role combination/separation, review cadence, decision procedures, model and
context configurations, and recovery policies; compare their net effect on
real accepted work as well as repeatable organizational fixtures. Qualify them
through the same evidence rules rather than rewarding code volume or allowing
self-assessment to authorize activation. That is self-hosted development, not permission for a running
agent to overwrite the live controller, its rules, or its database.

Controlled activation comes later. Before enabling it, move privileged
integration actions and immutable policy enforcement outside the replaceable
controller, into a separately installed supervisor or narrow broker. That
boundary owns the gate/write credentials and validates requests and independently
collected evidence. The successor cannot read those credentials, modify the
boundary or its baseline, or reach an equivalent privileged write path. A
read-only policy file alone cannot constrain code that holds the credentials.
This is a prerequisite for F5, not another service to build in F1/F2.

The incumbent produces a versioned successor artifact. The supervisor validates
independent conformance evidence, replays retained workflow fixtures, and starts
a canary against disposable resources. It quiesces the old controller and fences
its workers before activating a single new owner. It keeps a known-good binary
and a supported state rollback path. Irreversible state migrations are outside
the initial upgrade envelope; restoring an old SQLite backup alone cannot undo
external GitHub/cloud effects.

Automatic upgrades may replace only the designated application artifact and
compatible state. The supervisor, root authority, spending ceilings, and required
acceptance baseline remain installation dependencies outside that grant.
Qualification provides regression evidence, not proof that arbitrary successor
code is correct. If the controller cannot repair itself, the supervisor restarts
or restores the qualified version; if neither works, the installation stops
safely. There is no claim of indefinite self-sufficiency through loss of all
compute, credentials, or the ability to call a model.

The [implementation plan](docs/implementation-plan.md) defines when each promise
must be demonstrated. Evaluate the factory by accepted useful behavior, escaped
defects, recovery, time waiting for verification, and cost per accepted task.
Only increase automation complexity when those observations justify it. The
[autonomy qualification ladder](docs/implementation-plan.md#7-sustained-autonomy-qualification)
is part of delivery, not a retrospective availability test. Long-running claims
require evidence of useful progress, recovery, zero required interventions,
and intact acceptance and authority boundaries under injected and actual
failures.
