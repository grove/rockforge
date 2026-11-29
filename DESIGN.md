# Rockforge design

Status: proposed, 2026-11-29. This document records the initial decisions. It
authorizes no deployment, repository rule change, cloud spend, or public release.

## 1. Mission and scope

Build a reusable software engineering factory whose primary objective is
sustained useful project delivery without a person operating any normal
engineering feedback loop. Given a registered repository, a finite mission,
acceptance criteria, credentials, and resource limits, Rockforge selects and
replans execution within the prepared design, invokes agents,
checks and integrates changes, repairs regressions, and evaluates completion.
The target is zero required human interventions over long-running missions.
Optional external assessment and steering are strategic inputs, never routine
approvals or prerequisites for continued authorized execution.

The first useful product is **one existing, well-scoped task taken to an
independently checked merge without human intervention**. This is an intermediate
delivery, not a claim that autonomous project planning is solved. The subsequent
goal is a sustained autonomous project loop over a dependency graph, including
bounded investigation of delegated adjustments, recovery from stalled progress,
qualification
of a named product profile, and eventually controlled improvement of the factory
itself. F1/F2 prove the inner engineering loop; they do not establish the full
autonomy target.

Preparation is a prerequisite, not a factory role. The project owner (with
whatever design assistance they choose) establishes product requirements,
system architecture, architectural decisions and rationale (ADRs or equivalent),
component boundaries, interfaces, technology constraints, roadmap and
qualification criteria before admission. Rockforge executes that design; it
has no authority to originate a replacement product design or architecture.
Uncertainty may remain about implementation details or explicitly delegated
adjustments, provided the permitted alternatives or ranges, constraints,
selection criteria and evidence requirements are prepared upfront. Silence or
an incomplete design is not delegation. A mission names mandatory outcomes
separately from optional improvements; the planner cannot quietly omit
mandatory work to report completion.

A complementary objective is to increase the ability to deliver subsequent
authorized work. Accumulate useful engineering assets, turn them into
independently usable capabilities, and test whether those capabilities reduce
the cost or improve the quality of developing another capability. This serves
sustained useful delivery; it is not a separate mission, new authority, or
reason to delay the first runnable increments.

### Operating envelope

Start with one operator, one native macOS or Linux installation, one active
project, one coding worker at a time, GitHub, and pre-provisioned disposable
Linux worker resources. Independent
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

Rockforge is a factory around an autonomous coding harness, not a replacement
for one. Delegate codebase exploration, local implementation planning, editing,
test execution, debugging, context management and iterative repair within a
bounded attempt to Codex. Do not create a model loop, prompt-per-command
dispatcher, context compactor, tool executor or separate agent hierarchy to
duplicate those functions. A harness may pursue a persistent goal across
turns when supported and qualified. The controller observes and governs the
attempt at its boundary, not each ordinary engineering decision.

Own the project-level responsibilities that the harness cannot establish
independently: registered authority and budget, mandatory requirement
coverage, dependency and regression state, admission and recovery of effects
across attempts, protected evidence, and integration/qualification. A harness
report or goal completion is a proposal for acceptance, never acceptance
itself. Reuse available mechanisms for the remaining operational guarantees
where demonstrated, and implement only the gaps identified by F1.0.

```mermaid
flowchart TD
    P["Registered mission and operating policy"] --> C["Controller and SQLite state"]
    R["Project repository and GitHub"] --> C
    C --> W["Isolated coding job"]
    W --> A["Candidate commit"]
    A --> V["Protected local verification, then candidate PR/CI and independent review"]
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
| Project | On verified progress, regressions or a stall, update the execution frontier, investigate permitted adjustments, reconsider implementation strategies within the prepared design and qualify outcomes |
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
| Project director | Deliver the prepared mission; assess whole-project progress, prioritize execution within the registered roadmap, request replanning, investigation or containment; no product-design authority | Evidence-linked direction, priority proposals, risk and progress assessment |
| Architect | Assure conformance to prepared architecture and decisions; preserve cross-cutting invariants, interfaces and technical quality; evaluate explicitly delegated adjustments and identify design conflicts | Conformance findings, bounded adjustment proposals, design-conflict evidence |
| Planner | Decompose the prepared roadmap into a small execution frontier; protect requirement coverage, binding dependencies and critical-path delivery | Versioned task graph and rationale |
| Implementer | Produce a candidate for a bounded task; report limitations and diagnostic evidence | Candidate commit and attempt result |
| Verification specialist | Seek independent counterexamples, strengthen qualification coverage and propose checks; cannot certify its own candidate or replace the protected baseline | Test/experiment proposals, reproducible counterexamples, coverage findings |
| Code reviewer | Independently assess a candidate against contracts and collected evidence | Candidate-bound findings and verdict |
| Mission assurance | Independently challenge execution direction, plans, cumulative architectural conformance and capability claims against the prepared mission/design and observed evidence | Mission-level findings, coverage verdict, recommended corrections or bounded containment |
| Recovery specialist | Investigate recurring failures or stalls; propose an in-bound recovery strategy or experiment, or document a design conflict | Root-cause hypotheses, counterexamples and bounded recovery proposals |

The controller and protected verification harness are trusted deterministic
components, not agent roles. The director can steer work within the authorized
mission, but neither seniority nor an agent's verdict grants merge permission,
additional resources, changed requirements or release authority. Every task,
decision, priority change, and containment action is validated against the
current policy and persisted by the controller. The architect and planner
can propose implementation alternatives or explicitly delegated adjustments;
they cannot override a binding decision or expand delegation. The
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
execution plan or material bounded adjustment, at milestone/qualification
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
| Language | Python, uv dependency lock, Pydantic boundary models and ordinary typed domain logic | Profiling or deployment requirements show a concrete limitation |
| Durable execution | Harness-native lifecycle and recovery where qualified, minimal SQLite domain ledger/effect journal and OS supervision; DBOS only for a demonstrated residual gap and passing comparison | F1.0 capability evidence or a measured recovery/maintenance problem |
| Coding agent | Direct pinned Codex App Server is the preferred integration candidate; noninteractive CLI is the simple baseline and fallback; reuse native Goals and sessions where supported and qualified; installation-owned metered gateway boundary | F1.0 shows that the CLI suffices or another surface measurably improves acceptance quality, recovery or cost |
| Reasoning framework | Pydantic AI for bounded planning, direction, diagnosis and independent mission assurance; initially one pinned model configuration, introduced when the role is needed | Measured quality, cost or lifecycle limitations |
| Knowledge and evidence | Standard SQLite with explicit knowledge revisions and provenance; Git for code, designs and reusable assets; immutable local artifacts | Demonstrated retrieval, collaboration or storage bottleneck |
| Evaluation | pytest, focused fault injection and property-based tests (Hypothesis where useful); protected executable oracles | A measured evaluation need |
| Work tracking | GitHub issues/PRs plus local execution state; polling initially | Polling latency or rate limits justify webhooks |
| Workers | Reuse qualified workspace/runtime/launcher mechanisms; standalone disposable Linux clones/exports in rootless Podman, Podman Machine on macOS; harness sandboxing complements the outer boundary | A qualified simpler mechanism meets the same profile, or workloads require stronger isolation |
| Host portability | Native macOS (Apple Silicon first) and Linux controller; foreground CLI, optional launchd on macOS, systemd for Linux server | Additional operating systems or architectures require conformance evidence |
| Configuration | Small versioned TOML project file plus referenced Markdown and test commands | A concrete second project needs an extension |
| Observability | Structured events, persisted attempts, costs, and a status CLI | Operational evidence justifies an additional telemetry backend |

### Host portability and execution profiles

The control plane runs natively on macOS (Apple Silicon first; other macOS
architectures require conformance evidence) and Linux. Linux remains the
standard worker environment, not a requirement for the developer's host.
Start with a small worker lifecycle adapter and installation-selected profiles;
do not introduce another scheduler, database or platform-specific mission logic.

| Profile | Controller | Workers and intended use |
| --- | --- | --- |
| `local-test` | Native macOS or Linux, foreground | Fake workers and trusted, pre-authored fixtures only; never a sandbox or evidence of real isolation |
| `local-isolated` | Native macOS or Linux | Disposable Linux containers; rootless Podman in a dedicated Podman Machine VM on macOS, rootless Podman directly on Linux |
| `server` | Native Linux on dedicated compute, supervised by systemd | Same isolated Linux worker contract for sustained unattended operation |

Use a foreground CLI during development; launchd is an optional macOS
supervisor for local operation. Profile selection is installation-owned and
cannot be requested or downgraded by an agent or candidate project. All real
agent code execution, experiment and protected verification jobs require a
qualified isolated profile. Missing runtime, unavailable limits or failed
preflight block dispatch, never fall back to native execution.

Keep SQLite, immutable evidence, controller credentials and singleton locks
on the host's supported local filesystem outside worker/VM shares. Use only
explicitly provisioned per-job input/output staging and bounded validated
artifact transfer; do not share the host home, state directory, credential
stores, Git metadata or runtime socket. The trusted launcher selects the
expected runtime/VM identity and verifies mounts and permissions. On macOS,
inspect the VM's host shares and connections as well as container mounts;
default VM configuration is not an isolation proof. Containers share their
Linux kernel (on macOS, the VM kernel); neither profile is assumed suitable
for hostile multi-tenancy.

Pin compatible host tools, VM/runtime and architecture-specific image
digests (arm64 and amd64 where supported). Demonstrate CPU, memory, process,
disk, time, network and credential boundaries and the scoped metered gateway
on each claimed profile, including across the macOS VM boundary; never
substitute unrestricted VM networking or raw provider credentials. Run
offline jobs without network access. Record host OS/architecture, worker
architecture, image, runtime/VM, limits, filesystem and toolchain in evidence.
Emulated or VM benchmark results do not qualify a different target environment.

Persist runtime identity and launch intent before dispatch. On controller
restart, laptop sleep/resume, VM loss/restart or network interruption,
reconcile jobs, deadlines, generations, effects and reservations before
resuming; retain uncertainty, reject stale results and do not duplicate work.
An unreachable VM is not proof of job termination. Require verified cleanup
or fence the affected runtime; no availability claim during host suspension.
Exercise platform-specific durable file publication and restore on supported
local filesystems. Qualify profiles independently; host unit tests or a
Linux-only runtime test cannot establish macOS isolation or sustained autonomy.

See upstream [Podman Machine documentation](https://docs.podman.io/en/latest/markdown/podman-machine.1.html)
and [machine initialization options](https://docs.podman.io/en/latest/markdown/podman-machine-init.1.html).
Pin and test the selected versions and effective configuration before admission.

### Durable execution, reasoning and harness boundaries

Keep Rockforge and Rockwright in separate repositories with independent
installation, authority, state, dependency pins and release lifecycles. Preserve
the prepared-project handoff. Reuse proven patterns and conformance fixtures,
not a shared framework, live database or runtime dependency.

F1.0 starts with a pinned direct Codex CLI baseline (including native Goals
where the selected surface supports them), then evaluates direct App Server
as the preferred application integration. Map observed capabilities to the
required F1 contracts. Prefer App Server for its structured lifecycle, thread
and turn events, interruption and resumption when the pinned version and
qualified transport support the required behavior. Select the CLI instead
if it provides the necessary guarantees with less complexity or the App
Server route cannot be qualified. Reuse native session continuation,
interruption and recovery rather than reconstructing harness internals.
Keep one selected integration in F1; a fallback is an alternative design
choice, not automatic failover to an unqualified transport. A persistent thread is not authoritative project state; its
completion or usage report cannot certify the candidate, guarantee a hard
installation spending limit or reconcile arbitrary external effects.
A workspace is not by itself an isolation boundary.

Start with harness-native execution, the smallest qualifying SQLite
controller/effect journal and OS supervision. Only if F1.0 identifies a
residual workflow/recovery gap for which DBOS could reduce net complexity,
perform the bounded comparative spike before final F1.2 runtime selection.
If selected, DBOS owns workflow/step checkpoints and delivery/recovery
mechanics, not task readiness, authorization, resource reservations, evidence
validity, merge eligibility or mission outcome. The domain-owned SQLite
ledger remains authoritative; DBOS-managed tables (or a separate system
database) are execution checkpoints, not a second task ledger. Keep one
dispatcher and one owner of domain transitions. No permanent parallel
runtime is required.

Use deterministic workflow control, stable identities and replay-safe steps.
Persist domain intent before external effects and reconcile unknown outcomes
before retrying. GitHub, worker or provider operations may have executed
before a step checkpoint was saved. Every dispatch, replay, result acceptance
and cancellation rechecks current generation, authority and reservations;
a cached result is not current merge or acceptance authority. Back up and
restore both logical stores and referenced artifacts coherently, fence dispatch
and reconcile before resuming. No hosted DBOS service, PostgreSQL or distributed
deployment is an initial requirement. If local SQLite or the integration cannot
meet the guarantees, select the simpler fallback rather than widen deployment
or weaken policy. See [primary references](docs/references.md).

Pydantic AI is the preferred reasoning adapter, not the factory controller.
Use it for bounded structured planning, diagnosis and independent mission
assurance as those roles enter F3. F1/F2 retain one pinned Codex coding
adapter and a separate review invocation at F2; do not delay the initial
engineering loop for an additional reasoning framework or provider. Typed agent tools
may query approved knowledge or propose tasks and changes. Actual dispatch,
resource reservation, GitHub writes and evidence acceptance remain mediated by
trusted controller code. Pin model configuration, approved tools, allowance and
transport. Controller-owned metering applies to all model calls and retries.
Do not execute agent-generated code or unrestricted tools in the controller.

Pydantic AI documents native DBOS integration for model/MCP calls. Evaluate
it only with the selected pinned versions (prefer the documented
`DBOSDurability` capability inside an explicit DBOS workflow where available).
Custom tool I/O still needs explicit durable/reconciliation boundaries. A bounded
invocation does not require preserving an internal agent session.

The harness adapter starts a bounded job with a stable identity, observes,
cancels and collects normalized status, usage, results and artifact references.
Domain logic does not depend on Codex-specific events. Pydantic AI may propose
a coding job; the controller dispatches it using the existing isolation and
budget rules. Neither reasoning agents nor coding harnesses may certify
their own output. Add a second harness only for a demonstrated benefit, with
independent conformance; ACP and MCP are deferred interoperability options.

Use [Symphony's specification](docs/references.md#coding-agent-orchestration)
as reference material only for dispatch, workspaces and reconciliation
patterns. OpenAI explicitly positions Symphony as a reference implementation,
not a maintained standalone product. Do not depend on, fork, vendor or run
Symphony as part of F1.0 or the factory; no Symphony integration spike is
required. Build the thin controller around direct Codex, not an additional
orchestrator. No second authoritative scheduler, autonomous retries that
bypass reservations, or unregistered tracker/remote writes.
Defer Microsoft Agent Framework, Temporal,
Durable Task, ACP, MCP, Dolt/DoltLite, PostgreSQL, vector search, dashboards and
OpenTelemetry until an observed problem justifies them. Retain explicit knowledge
revisions, provenance, counterevidence and invalidation in standard SQLite;
do not conflate knowledge rollback with rollback of external effects or spend.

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

Freeze the registered acceptance recipe, oracle revisions, minimum suites and
transitive trusted inputs. Enforce protected paths and the pinned harness as
specified in [protected verification](docs/project-contract.md#protected-verification).
Author-added tests are supplemental, not replacements. Reject forbidden
changes before independent candidate verification or push. Modifying a test runner, model,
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
| Product design and targets | Prepared by the external mission owner; agents cannot redefine them. Prepared parameter ranges and selection rules may delegate tuning, not product intent. |
| Binding architecture and decisions | Prepared system structure, component boundaries, interfaces, technology choices and ADRs (or equivalent); agents must conform. Changes outside explicit adjustment bounds require an authorized external revision. |
| Bounded adjustments | Architect/director may propose implementation-level or expressly delegated architectural adjustments within prepared alternatives/ranges, constraints and criteria; material adjustments require independent conformance review and evidence. |
| Execution roadmap and resource allocation | Director/planner may sequence and decompose work and retire already-designated optional work when permitted; binding milestones/dependencies, mandatory obligations and spend history persist. |
| Implementation | Workers propose bounded changes subject to the registered contracts and acceptance gate |

A target marked mandatory is not adjustable merely because it is numerical.
Do not infer which layer a statement belongs to from its heading or a model's
interpretation. Registration pins approved design and decision references;
unspecified, ambiguous or contradictory authority grants no adjustment.
F1 validates a static approved mapping of mandatory requirements, incremental
task/capability predicates, claims to evidence, protected inputs and allowed
scope, including protected binding design records and task conformance
obligations. Reject uncovered obligations, omitted checks and attempted
overrides; no constitution interpretation or delegated-choice engine is needed
in F1. F3 adds typed, revision-bound proposals for execution replanning and
bounded adjustments. A material adjustment names its exact prepared grant,
allowed range or alternative, constraints, rationale, old and new implementation
choices, migration/rollback implications, affected evidence and independent
conformance verdict. The controller checks grant and evidence identity;
semantic conformance requires independent assessment, not merely path or
schema validation. No retroactive reclassification, change to binding design,
relaxation of a guarantee or authority increase is permitted through this route.

The goal is autonomy to abandon a failed implementation approach, including
substantial sunk work, rather than autonomy to change the prepared design when
an approach fails. If all reasonable authorized alternatives fail, record the
conflicting design decision and requirement, reproducible evidence, alternatives
tried, affected dependencies and possible externally reviewable remedies.
Block affected work, continue independent eligible work and finish with an
honest blocked mission if no authorized progress remains. An optional external
checkpoint may surface the conflict but is not a routine approval step. Only
an authorized external revision may alter protected design, mission or operating
envelope; a proposed remedy is not permission to implement it.

## 5. Task records and lifecycle

A task is a small behavior change or experiment linked to a mission requirement.
It records: stable ID, dependencies, in/out of scope, contract references,
acceptance cases, affected interfaces, risk, required suites, allowed files or
ownership scope, attempt limits, and cost reservation. Large tasks are split
before execution. File scopes help avoid conflicts; they are not a proof that
two changes are semantically independent.

The controller owns five orthogonal persisted dimensions: mission outcome,
task state, attempt phase, external effect state and operational restrictions.
No agent result directly writes any of them. The following transition families
are normative; unspecified transitions are denied. A transition checks current
generation/revisions, prerequisites, scope, applicable restrictions, deadlines
and reservations, then atomically records state, reason, evidence references,
transition log and any necessary effect intent in SQLite. External actions
occur after commit, never inside a database transaction.

### Mission and task states

A mission is active until the controller records one of the four terminal
outcomes in section 9. A stop request suppresses new dispatch while cancellation,
cleanup and effect reconciliation proceed. Non-success terminal outcomes can
retain unresolved effects; successful completion cannot. Mission completion
requires the quiescent boundary specified in section 9. Reopening a terminal
mission requires a new authorization; task reopens within an active mission
preserve consumption, obligations and effect history.

Persist observation/containment obligations separately from historical task and
mission outcomes, keyed by repository, affected scope, effect and actual merged
revision (or verified local candidate for F1). An obligation is pending,
observing, contained-but-unqualified, or resolved with current evidence.
A confirmed regression invalidates affected evidence and imposes the applicable
integration freeze atomically with recording the failure; only independently
verified repair/requalification resolves it. Cancellation never clears an
obligation. The controller can reconcile, observe and perform already authorized
bounded containment/cleanup after a non-success terminal outcome, using reserved
resources, without resuming ordinary mission work. If repair is outside that
authority or allowance, persist the unresolved obligation and report the blocker;
a new authorized mission must address it. Do not imply that recording a task as
cancelled or blocked closes the associated obligation.

| From | To | Trigger and guard |
| --- | --- | --- |
| New | pending | Validated task admitted |
| pending, waiting | ready | Dependencies, wake conditions, authority and allowance valid; no resume of existing candidate needed |
| ready | running | Atomic claim, new attempt generation, reservation |
| running | checking | Current worker terminated with a sanitized candidate |
| running, checking, integrating | repairing | Recoverable failure/conflict; retry allowance remains, worker terminated and conflicting effects reconciled |
| repairing | waiting, ready | Persist bounded backoff or changed strategy; no conflicting live work |
| ready, running, checking, integrating, observing | waiting | Temporary failure; persist resume phase, deadline and wake condition; stop/reconcile conflicting live work before resume |
| waiting | checking, integrating, observing | Resume recorded candidate/observation phase after reconciliation and revalidation; stale acceptance returns to checking; no repeat merge once confirmed |
| checking | integrating | F2 local checks, required remote CI and independent review pass for exact current identity |
| checking | done | F1 local-only checks pass; no merge claimed |
| integrating | checking | Governing identity/evidence changed; invalidate affected acceptance |
| integrating | observing | Actual merge confirmed and merged identity recorded |
| observing | done | Required observation succeeds at exact merged identity |
| observing, done | regressed | Confirmed regression, including later discovery in a previously done task; preserve candidate/merged identity, invalidate affected evidence, freeze affected integration and admit linked containment |
| regressed | done | Linked repair/revert resolves obligation and independent requalification passes; preserve original merge/failure |
| pending, waiting, ready, running, checking, repairing, integrating, observing, regressed | blocked | Deadline/allowance exhausted, unresolved effect or mandatory condition; retain merged identity if any |
| blocked | pending, waiting, ready, checking, observing, regressed | Authorized reopen with new relevant evidence or allowance and reconciled ownership/effects; derive phase from recorded facts, never repeat a confirmed merge |
| pending, waiting, ready, running, checking, repairing, integrating, observing, regressed, blocked | cancelling | Persist stop request; suppress new work except termination, observation and reconciliation |
| cancelling | cancelled | Worker termination and in-flight effects confirmed; retain any merged identity and unresolved obligations |
| cancelling | blocked | Cancellation deadline expired with uncertainty; retain cancellation pending |
| blocked (cancellation pending) | cancelling | Reconciliation becomes possible; no new implementation/integration |

A blocked task with cancellation pending may only resume cancellation. A
regressed task does not dispatch implementation as though its original merge
never happened. Linked containment tasks use normal admission and remaining
allowance. Even a cancelled task can retain a confirmed merge and require
containment; cancellation cannot erase history or qualify a requirement.
Dependencies unlock on current evidence for the specifically registered
prerequisite capability, not a task label or necessarily the full requirement.
Task acceptance, dependency satisfaction and full requirement completion
are distinct predicates in the [incremental acceptance contract](docs/project-contract.md#incremental-acceptance-and-dependency-contracts).
Established capabilities enter the regression floor. Invalidate affected
downstream evidence and suppress promotion on regression; stop/revalidate
in-flight dependent work and reject stale results. Observation obligations
and integration fences are repository/scope-level and survive mission
termination; successor mission admission must respect unresolved effects
and restrictions in that scope.

Transient post-merge infrastructure failures or missing observation retain the
merge and enter bounded observation waits; no inferred product defect or
automatic revert. Expiry blocks with observation incomplete. Reproduced
defects or independently decisive failures are regressions. A late merge
confirmation during blocked/cancelled reconciliation is recorded immediately
and creates or advances a pending observation obligation in the same local
transaction; preserve the task's historical outcome. Observe the actual merged
revision, retain incomplete observations, or record a regression and freeze the
affected scope without issuing a second merge. A contradictory external effect
discovered after completion invalidates the current qualification, records a
completion-invariant violation, and triggers the same containment path.

### Attempts, effects and operational modes

An attempt has immutable task/attempt ID, monotonically increasing generation,
reservation, phase deadline, heartbeat and worker identity. Phases are reserved
→ launching → running → collecting → succeeded or failed. Failure before
launch/run can finish directly only when no worker or ambiguous launch remains.
Cancellation, timeout or loss of contact enters stopping, then failed or
cancelled only after termination is proven. Uncertain workers remain
quarantined with capacity reserved. Reconcile usage; unknown costs retain
conservative reservations even after termination. Reject stale/late results;
persist deadlines and retry counters across restart.

| Effect state | Allowed next state and meaning |
| --- | --- |
| intent_recorded | in_flight before first call; failed_confirmed if proven never issued and abandoned |
| in_flight | confirmed, failed_confirmed or ambiguous based on observed outcome; after restart treat as ambiguous until inspected |
| ambiguous | confirmed or failed_confirmed only from authoritative reconciliation; otherwise remain ambiguous |
| confirmed, failed_confirmed | reconciled after recording outcome identity, accounting and linked state consequences |
| reconciled | Terminal historical record; retry only through a new authorized intent after confirmed failure or a proven provider idempotency protocol |

Timeout is not evidence of failure. Allocate stable operation keys and
discoverable identities before the provider call. Completion and accounting
updates are atomic locally; no cross-store atomicity is assumed.

Operational restrictions compose; the most restrictive applicable rule wins.

| Restriction | Permitted actions and exit |
| --- | --- |
| healthy | Normal authorized dispatch, integration and observation |
| reconciliation_only | Inspect ownership, remote effects, budgets and evidence; termination/cleanup and explicitly safe recovery allowed; exit after required reconciliation |
| integration_frozen | No affected integration/promotion except specifically admitted containment repairs; observation and independent work allowed; exit on valid requalification |
| quarantined | No new execution or privileged dispatch in affected trust scope; preserve evidence, reconcile/contain through trusted path; exit only after trust and authority re-established |

Persist scope, cause, required exit evidence and revision. Reconciliation must
not clear a pre-existing freeze or quarantine. Stop requests, deadlines and
budget exhaustion do not authorize new external effects beyond reserved recovery.

### One task through the system

1. **Admit.** Validate task, dependencies and policy; reserve resources, atomically
   claim a generation and snapshot target, contract and policy.
2. **Implement.** Run a bounded coding job in a disposable standalone clone.
   Extract a bounded patch; worker reports and references are not authoritative.
3. **Local verification.** Reconstruct from pinned base in a clean controller
   repository without executing candidate code there. Align to current target;
   reject conflicts/forbidden changes; run protected baseline and collect
   independent observations. F1 ends here with local evidence, not a merge.
4. **Publish and CI (F2).** Only after local acceptance, publish/update the
   owned candidate PR. Wait for registered required CI jobs for that exact head,
   excluding the final Rockforge acceptance check and PR approvals.
5. **Independent review.** Review exact head, base, policy and CI/local evidence
   in a fresh invocation. Blocking findings close only through independent
   review or a predeclared deterministic rule. Changes invalidate affected
   results. Repair returns to local validation and checks.
6. **Integrate and observe.** Follow section 6, including final recheck, protected
   merge, actual merged tree confirmation and observation. Unlock dependencies
   only on current qualifying evidence.

Within F2's top-level `checking` state, persist explicit sub-phases for
local protected verification, owned PR publication/reconciliation, required
remote CI, and independent review. Record each stage's deadline, effect
identity where applicable, completed evidence references and candidate/base,
contract and policy identity. Commit validated stage completion and next
stage together. On restart or resume from `waiting`, reconcile in-flight
effects first and revalidate prerequisites and retained evidence. Resume
from the earliest incomplete or invalidated stage; skip only a stage whose
recorded evidence is still valid. In particular, publication must never
proceed without current local verification, and review must never proceed
without current required CI. Do not reset budgets/deadlines or blindly
repeat a completed external effect. F2.1/F2.2 test crashes and resumes at
these boundaries; no additional top-level task states are needed.

The initial implementation uses one repair budget, for example three total
coding attempts per task, capped by policy. Replanning cannot reset attempts or
spend. No unbounded agent debate or recursive creation of retry tasks.

Keep correction local to the failing task or affected capability. A correction
brief assembled from existing attempt, task and evidence records identifies the
failed obligation, verdict and failure class, reproducible evidence, candidate
and base, permitted repair scope, prior remedies and remaining allowance. Do
not redispatch unaffected accepted work merely because another task failed.
Preserve its source changes and history; revalidate or invalidate its evidence
when dependencies, governing identity or shared invariants change. If a repair
requires a wider scope, reject the out-of-scope candidate and use the existing
bounded recovery/replanning path; scope changes require normal admission and
cannot broaden mission authority. Retry exhaustion is a diagnostic input, not
proof that the plan is wrong. Codex retains the inner repair loop; this is the
contract for correction across factory attempt boundaries.

### Risk and independence

| Change | Acceptance |
| --- | --- |
| Ordinary implementation under a stable contract | Registered checks, one independent review, and post-merge observation |
| Persistence, concurrency, auth, formats, or acceptance infrastructure | Contract-specific failure/negative-control tests and an additional domain review when boundaries cross |
| New invariant, broader permissions, unsupported release destination | Block unless explicitly covered by the mission's standing decision policy |

Use the existing risk classification and effect policy conservatively: consider
blast radius (affected capabilities and consumers), reversibility of actual
consequences, strength and independence of evidence, downstream external
effects and relevant regression/recovery history. A code revert may not undo
a migration or deployment. Unknown impact escalates checks or blocks an effect
whose consequences cannot be bounded under the current grant. Use these
considerations in task decomposition, admission, verification and recovery;
no model confidence score substitutes for evidence or permits a prohibited
effect. Hard-to-reverse effects need the existing explicit standing authority
and applicable qualification and containment rules, not routine human approval.
No new risk scoring engine is required.

Different sessions or model families do not guarantee independent reasoning.
F3.5 explicitly measures correlated false negatives when director and assurance
share a model on planted errors with independently scored outcomes. Separate
invocations establish role separation, not statistical independence.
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

Start with serialized integration; do not require GitHub's merge queue.
F2 supports one protected branch under classic protection or repository
rulesets only when PR-only updates, exclusive normal integration authority,
strict up-to-date checks, expected check source, no bypass and merge-commit
semantics can all be demonstrated by preflight and real negative tests. See [GitHub integration profile](docs/project-contract.md#github-integration-profile).
Unknown rules, other normal integration actors or incompatible approval
requirements block automatic integration. A GitHub check conclusion alone
cannot enforce Rockforge's full merge authorization. Only the controller's
current, unconsumed authorization for the exact PR, head, base, policy,
contract, evidence and authority epoch permits a merge request. The controller
journals that authorization and consumes it in the same transaction that marks
its merge intent in flight. This durable transition is the dispatch boundary;
keep the integration fence through the external call, not a SQLite transaction.
Serialize cancellation, policy/contract changes and evidence invalidation
against that boundary. If invalidation wins before dispatch, issue no merge and
reconcile/revoke obsolete gate publication. If a crash or stop occurs after the
boundary, do not initiate a fresh call from the old intent on restart; reconcile
it as potentially issued, and require a new current authorization before any
permitted retry.
If dispatch wins, cancellation cannot retract the request: hold the integration
fence, reconcile its actual outcome and observe/contain it as needed. Never
infer revocation from a timeout or from replacing a check.

Trusted administrators can change effective rules; coordinate those changes
by first stopping integration, reconciling issued effects and re-establishing
the verified authority boundary. Unexpected rule, actor or target changes
freeze integration and invalidate affected authorization/evidence. Do not
claim an atomic transaction with GitHub or protection against a trusted
administrator deliberately breaking the boundary.

1. Build head `H` containing current target `B` in the clean controller
   repository, using a non-forced update of the owned branch. Use normal
   merge/update or repair on conflict. Run path and local protected checks for
   exact `(H,B)` before publication; no ordinary protected/workflow edits pushed.
   Preflight the frozen downstream effect profile for the specific remote
   action, including triggered code execution, credentials, destinations and
   reserved exposure. No publication if the profile is unknown or excessive.
2. Publish/update the uniquely owned candidate PR. Wait for required remote CI
   excluding the final Rockforge gate and PR approvals. Check exact candidate,
   expected source, tested revision/tree and actual job set using the CI identity
   rules below. Missing, cancelled, skipped or timed-out checks fail; not_applicable needs preapproved applicability and cannot
   replace a mandatory GitHub-required job.
3. Obtain independent review of head, base, policy, contract and local/CI
   evidence. If existing policy requires GitHub approvals, use a distinct
   eligible reviewer identity, never the PR author. Changes to head, base,
   policy or required evidence invalidate affected checks/review; return to
   alignment, local checks, publication/CI and review as needed. Invalidate the
   controller authorization immediately and reconcile/revoke or supersede any
   obsolete published gate result. Do not treat an old success on the same SHA
   as authorization under a new policy or after cancellation. If the remote
   result or authority boundary is uncertain, freeze integration until resolved.
4. Recheck head, base, effective rules, checks, review and downstream effect
   profile for gate publication and merge, including deployment triggers.
   Emit controller-owned
   acceptance for the verified head as required by the supported GitHub rule
   profile, revalidate the controller authorization immediately before dispatch,
   request a merge commit with expected head SHA H, then reconcile actual
   outcome. The API head guard does not guard the
   base; strict server rules and serialized integration are necessary.
   Verify actual ancestry and tree equal accepted candidate at intended base.
   Never blindly retry ambiguous publication or merge.
5. Observe required checks at the actual merged revision. Transient/missing
   observation is bounded re-observation, not automatically a regression.
   A confirmed regression marks the task regressed, freezes affected
   integration/promotion and creates a linked checked repair/revert task.
   Revert against current main and dependent changes; never reset a shared
   branch or automatically roll back durable production data as a code revert.

The controller enforces the frozen approved claim/evidence mapping and
current-evidence selection in the [project contract](docs/project-contract.md#current-evidence-and-contradictory-observations).
Protected registration approval establishes the intended semantic support;
runtime validation enforces that approval, not semantic truth. An admissible
later failure or unresolved conflicting observation invalidates affected
qualification, even when the candidate identity is unchanged. Preserve
historical passes and failures; a new pass cannot silently supersede a
negative result. Resolve only through registered independent evidence.

### Remote CI and merge evidence identity

Record repository/PR, intended base B, candidate head H, synthetic PR test merge
commit T if used, actual CI checkout commit C and tested tree, trusted workflow/
job/check producer and run identity, and actual merged revision M separately.
For initial F2, support head CI (C = H and H contains B) and a synthetic test merge
CI only when the adapter independently establishes that T has parents B and H
in the expected order, its tree equals the accepted H tree, C = T, and the
required checks are attributable to that exact run and checkout. Independently
verify Git objects and protected workflow/runner evidence; an agent or candidate
log asserting the checkout is not sufficient. A check attached to H or T alone
does not establish what ran. Unknown check-selection semantics, other checkout
strategies, unresolved ancestry or differing tested trees block automatic merge.
Preflight the actual GitHub required-check selection for each admitted execution
form, including the final gate association; if a form cannot be enforced, it
is unsupported rather than approximated.

Review and authorization bind the complete verified identity tuple and evidence.
A change to H, B, T, C, relevant run/check evidence or policy invalidates affected
results; identical trees alone do not transfer revision-sensitive evidence.
After merge confirm M's actual parents and tree match the authorized B/H and
accepted candidate. Record M separately even if its tree equals H or T.
Require post-merge observations at M and rerun revision-sensitive checks as
needed; do not manufacture an M-bound result from an H/T-bound CI conclusion.

GitHub can accept skipped/neutral conclusions under some rules. Rockforge's
aggregate check is stricter and validates source, candidate and expected job
set. Its credential never enters project CI. Never wait for the final gate
before the review that produces it. See [GitHub references](docs/references.md#github-integration).

### Verification assurance

Independent test execution proves that a registered check ran; it does not
prove that the check is adequate. The verification specialist proposes stronger
tests and counterexamples. Add an independent verification-assurance function
to challenge the checkers themselves, the sufficiency of the acceptance map,
and correlations between implementation and oracle. Initially this is an independent non-author invocation of an existing reviewer
or mission-assurance role as appropriate, plus the deterministic negative-control
harness, not a ninth role or another framework. F1/F2 test known bad candidates and the protected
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
backup procedure and retain off-host backups plus evidence. Before committing a
SQLite reference to evidence, write the immutable content-addressed file to a
temporary file, fsync, atomically rename and fsync the parent directory; verify
digest and size. Orphan files can be collected later. Exclude evidence GC while
creating a SQLite online backup, then copy/verify the snapshot's referenced
immutable files and manifest. Publish backup as usable only after durable
verification. Restore rejects missing/corrupt referenced evidence and remains
reconciliation-only; never reconstruct passing evidence by guessing.

An OS singleton lock prevents two controllers using the same state directory.
Worker launch/stop are external effects. Before launch persist the deterministic
runtime name and ownership labels (installation, task, attempt, generation) and
intent; pass them to the runtime. Reconcile by these identities even if the
returned container ID was lost; verify labels before adoption/termination.
Never reuse a name while existence is uncertain.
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
5. Investigate an explicitly preauthorized adjustment using frozen experiment
   criteria. If the prepared design or authority would have to change, document
   the design conflict and block affected work; continue independent work.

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

Record usage and conservative monetary exposure for every billable service:
model requests, CI (including workflows triggered by publication or updates),
workers/hosts, external verification, storage, network and cleanup. A CLI
usage report or billing alert is not a hard cap. Before any billable effect,
including one that triggers downstream charges, atomically reserve the
maximum remaining exposure and enforce the invariant

    spent + reserved + new_exposure <= authorized

in one currency using conservative integer monetary units and versioned pricing.
Here spent is accounted consumption; reserved is outstanding exposure not yet
accounted as spent, including protected recovery/cleanup capacity; new_exposure
is the additional worst-case cost not already reserved. Charge usage against
its reservation without double counting; do not release uncertain exposure
on timeout or worker exit. Account for provider retries, concurrency, minimum
charges, billing delays and remaining resource lifetime. Limit recurring or
automatically triggered services at the provider or trusted boundary, including
the cost of stopping them. A PR publish/update cannot proceed if its possible
CI charges lack a bounded reservation.

A strict monetary envelope requires demonstrated enforceable limits across
all relevant services, not only the F1 model gateway. Reject admission or
a new effect if the bound is unavailable or would exceed the remaining
allowance; do not rely on eventual invoice reconciliation to enforce it.
Separately authorized non-strict development experiments may disclose known
exposure and uncertainty, but cannot claim a hard monetary cap. Local runtime,
job-count and resource limits still apply. Missing usage never becomes zero
cost.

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

### Engineering improvement and compounding

Apply the distinction between investigation (the software farm) and delivery
(the software factory) from
[Compounding Engineering](https://grove.github.io/compounding-engineering/foundations.html)
inside the existing project feedback loop. The factory delivers prepared work;
investigation starts with a consequential question exposed by delivery or
qualification. Both use the same bounded jobs, durable records, task admission
and authority model. Do not introduce another scheduler, permanent agent role,
service or knowledge platform for this purpose.

At F1/F2, retain the existing observations and reproducible failures so later
work can use them. At F3, the director may propose a small investigation when
evidence identifies a recurring problem, wait, costly handoff, or other
constraint on useful delivery. Investigate the cause rather than treating
every exception as a reason for more retries, agents or review. Compare using
an existing capability, eliminating unnecessary work, simplifying, redesigning
a permitted workflow or implementation boundary, automating, accelerating,
and doing nothing. A quicker local step is not a benefit if the end-to-end
outcome does not improve.

The prepared design remains binding. Improvements to a target project must
conform to its approved requirements, architecture, interfaces, technology
constraints and qualification criteria. Material adjustments require the
existing explicit delegation and independent review. An out-of-bounds design
alternative may be reported with evidence for external preparation or steering,
but cannot be implemented or admitted as discretionary work. Improving the
factory's own methods does not grant authority to change its active policy,
protected verifier or live controller; section 10 governs activation.

Use the existing decision/experiment and task records for material investments.
State the outcome and suspected constraint, alternatives, baseline and
prediction, quality bar, delegated scope, cost and displaced work, stop/review
condition, and who or what will use and maintain the result. Include build,
adaptation, investigation, operation, verification and upkeep. Name a possible
follow-on capability and what it could inherit, if there is one. Independent
mission assurance challenges the proposal and evidence under the existing
risk policy. Use the existing allocation and reserves; do not mandate a fixed
investment percentage or introduce routine external approvals. A finding that
supports no change is a valid outcome.

Distinguish a retained asset (such as a fixture), a recurring saving from
using it, a qualified capability that combines assets, and a compounding
effect: earlier assets measurably reduce the cost or improve the quality of
developing a distinct subsequent capability after adaptation and upkeep.
Reinvesting savings can be valuable but is not itself evidence of that effect.
Record observed outcomes and alternative explanations, including failed
investments. Revisit, simplify or retire obsolete optional assets within
authority; protected acceptance evidence and mandatory controls keep their
existing retention, invalidation and change rules.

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
Workers use standalone disposable clones/exports with private Git metadata,
never mounted host worktrees or shared Git object directories/alternates.
Use trusted export/clone without hardlinks, inherited hooks, credential helpers,
credential-bearing remotes or untrusted configuration. No host Docker socket,
privileged container, host home, controller state, signing key, production
credential or GitHub write token is available to project code.

A coding worker exports a bounded patch/tree against its assigned base.
Validate changed paths, file types, size/count, rename/delete endpoints and
final tree; reject traversal, metadata tricks, unexpected gitlinks/submodules,
`.gitmodules` changes and protected paths. The initial profile rejects all
symlinks and submodules. Reconstruct in a fresh controller-owned repository
with hooks, filters and external helpers disabled; never import worker Git
objects/configuration, execute candidate code there or follow worker paths.
Only the controller creates/publishes the verified commit. Verification uses
fresh disposable candidate execution environments.

Use a scoped GitHub App held by the controller for content/PR writes and the
gate check, no Administration write or bypass. Read-only rule permissions
are allowed as required by the supported profile. F1–F4 trust the pinned
controller; F5 adds the separate authority boundary. F2 must demonstrate that
workers cannot forge the gate or merge their own changes.

F1.3 qualifies the smallest installation-owned metered model gateway
implementation or reusable component that meets the following contract;
provider credentials remain outside worker mounts and environments. Each coding job gets only a revocable
job-scoped gateway capability; treat it as exposed to all job subprocesses.
Bind it to job identity, allowed provider/model/protocol, request/time/output
limits and resource reservation. Reject arbitrary destinations, credential
overrides, unapproved tools and generic forwarding; redact logs, meter requests,
revoke at stop/expiry and reconcile in-flight exposure. A Unix socket or
isolated local bridge is acceptable only when tested with the selected pinned
Codex integration (App Server or CLI) and runtime. The gateway is not a
general HTTP tunnel.

Verification workers use network-disabled containers, read-only prepopulated
dependency caches and no model credentials. Coding workers have no direct
external egress or host networking; expose only the job gateway endpoint
through an enforceable boundary. Before real F1 coding work, demonstrate
CLI/runtime compatibility on actual Linux workers in each claimed host
profile (including the macOS VM transport): structured output, cancellation,
endpoint authentication, subprocess exposure, direct network denial,
unauthorized route/model rejection, conservative request accounting and
unknown usage. If unsupported, stop and revise adapter/transport; never
silently inject raw provider keys or disable the sandbox. Stage offline
dependencies through trusted provisioning. Separate scoped service/cloud
test jobs are explicitly registered exceptions, not implicit egress grants.

Pin worker images, locks and executable dependency sources. Changes to
dependencies, toolchains, CI runners or model configuration require impact
review and affected rechecks. Private source leaves only through registered
destinations. Verify retained artifact integrity and redact/restrict evidence.

All issue bodies, source files, dependency logs, and model outputs are untrusted.
Use argument arrays for subprocesses, never interpolate issue text into shell
commands; validate paths and extracted artifacts against traversal and symlinks.
Prompt-injection resistance comes from capability boundaries as well as clear
instructions. A model review alone does not enforce security.

The initial container profiles share the Linux worker kernel (the VM kernel
on macOS) and are not advertised as hostile multi-tenant isolation. Use
dedicated compute for sustained service and upgrade to appropriately isolated
disposable VMs before accepting that threat model. Do not execute arbitrary public PR code
on a persistent privileged runner. Candidate publication is an execution
boundary, even for an unchanged workflow or a checked PR that will not merge.
Before any triggering write, enforce the registered [downstream effect profile](docs/project-contract.md#publication-and-downstream-effect-profile),
including recursively triggered workflows/integrations, credentials, runner
privileges, artifacts/caches, permitted external destinations and release or
deployment effects. Candidate CI is unprivileged and disposable; cloud
qualification runs in a separate explicitly scoped environment with cleanup
limits. Unknown or excessive downstream authority blocks the triggering
write, not just the later acceptance gate.

## 9. Planning, decisions, and qualification

Add planning after the task loop is proven. The planner proposes a small ready
frontier of tasks from unmet mission requirements. It does not generate hundreds
of speculative issues. The controller checks schema, dependency acyclicity,
scope, budget, and duplicate identities; an independent planning review checks
coverage and whether acceptance matches the requirement. Semantic correctness
of a plan is not something schema validation can prove.

Accepted plans bind task IDs to requirement IDs and prerequisite capabilities.
Independently reviewed splits retain the parent's unmet obligations and
already-established regression floor. Partial incremental acceptance may
unlock specific dependencies while full requirement evidence remains
nonpassing. Completed issues and a green dashboard cannot satisfy a missing
capability test. Replan on new evidence, not on a timer that repeatedly
rewrites the roadmap. Prioritize regressions, finishing work, and unblocking the
critical path before creating more parallel work.

At F3, justify each proposed prerequisite by naming the capability or evidence
that the dependent task needs and the invariant, interface or obligation it
protects. Independent planning review challenges unnecessary sequencing,
missing dependencies and decomposition that splits inseparable obligations.
Distinguish semantic dependencies from execution restrictions such as conflicting
ownership, resource capacity, protected integration serialization and effect
ordering. A lack of a data dependency does not establish safe concurrency;
apply existing controller restrictions independently of the semantic graph.
A serial executor can still advance independent eligible work while a true
prerequisite is blocked. Exploit concurrency only at the existing measured F4
boundary; no additional graph engine or scheduler is needed.

Execution plans and candidates must conform to the prepared architecture and
binding decisions. Ordinary implementation choices need no separate design
approval. Material adjustments require a bounded experiment record referencing
the exact prepared delegation: question, constraints, permitted alternatives or
range, frozen criteria, resource limit, independent observations, conformance
verdict and chosen consequence. If no alternative qualifies, block the affected
dependency or use an explicitly authorized fallback. Agents cannot relax a
product promise, reopen a settled architectural decision, invent a business
result or raise their authority. Out-of-bounds alternatives may be reported
as externally reviewable remedies, not executed as mission work.

For material implementation uncertainty within a prepared delegation, prefer
competing hypotheses and small disposable experiments to open-ended design
debate. Use prepared criteria and constraints; record the baseline, maximum
cost/duration and stop/selection rule before running alternatives. Separate proponents and independent evaluation where
the risk warrants it; they may run serially on the same infrastructure.
Use comparable workloads, resource accounting and negative controls. Include
the incumbent, a permitted simpler option or doing nothing when meaningful. Compare
correctness first, then lifetime implementation, operation and verification
cost, and predeclared product targets. An inconclusive result is not a pass;
choose only a qualifying option or an explicitly permitted fallback. Record
why alternatives were rejected and what new evidence would justify revisiting
a delegated choice (not a binding design decision). Merge only the selected implementation through normal qualification;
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
an agent declaring the project finished. Required architectural conformance
evidence is part of qualification against the prepared design.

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

Separate correction of the present task from learning that changes a later
plan. At F3, derive candidate planning constraints from independently accepted
outcomes, reproduced failures and diagnosed causes, not merely from model
summaries. Reuse the existing knowledge and decision records: state the
observation, supporting evidence and applicable revisions, the proposed
planning consequence (for example, group coupled obligations or avoid a
redundant dependency), scope, limitations and revisit/invalidation condition.
A supported finding is an input to the planner's handoff, not a new source of
product requirements, binding architecture, authority or protected acceptance
rules. Independent assurance checks material consequences, applicability and
provenance. Record how a later plan applied the relevant finding, why it was
inapplicable, or what evidence justified a different in-bound choice. A stale,
contradicted or unresolved finding cannot silently become a binding rule.

Exercise this learning path in F3.3/F3.5: after a diagnosed decomposition or
sequencing problem, use a fresh planner on a different comparable case and
independently assess whether the retained finding changes planning decisions
and improves useful delivery without losing required coverage or weakening
checks. Compare to a baseline without that finding; count rework, retries,
time, cost and knowledge maintenance. A null or negative result is admissible
and must not be reported as improvement. Retain useful F1/F2 evidence through
existing records; do not implement a new learning subsystem in those gates.

For a useful engineering capability, retain a concise evidence-linked record
in the existing handoff or decision records: what a fresh authorized worker can
reliably accomplish, its prerequisites and limits, source revisions, costs,
qualification evidence, and potential later uses. Distinguish proposed from
demonstrated capabilities. Test transfer to an unfamiliar case using fresh
sessions and independently evaluated predictions or results; retrieving a
summary is not proof of understanding. Record when the capability is
inapplicable or needs requalification. Share across registered projects only
where installation policy permits; project-specific knowledge and domain
oracles remain with their project. This does not require a separate catalogue
or new mandatory project contract fields.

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
qualification and missing evidence, architectural conformance, bounded
adjustments and unresolved design conflicts,
recovery history, risks/technical debt, expenditure, useful throughput and the
next plan. Reports are projections of observed state; failures to publish or
receive feedback do not block unrelated work. A checkpoint is not a state
transition requiring approval. Without feedback, continue under the incumbent
mandate; if the mission is already terminal, remain available for new authority.

External parties (including AI-assisted reviewers) may inspect a checkpoint or
submit steering through an authenticated operator-controlled interface. A
steering proposal names its base mission/policy revision, desired priority,
scope, design or constraint changes, rationale and authorization. Ordinary comments,
agent output and checkpoint reports cannot grant authority. Apply an authorized
change at a reconciled boundary, recording the previous revision, new revision,
affected work, evidence invalidation and remaining resources. Reject stale or
unauthorized changes; pause/cancel only on an explicit valid instruction or
existing safety rule, not silence. Changes to protected requirements, binding
design or its delegation bounds, spending ceilings or external permissions
require a separate installation-authorized
revision; already-spent resources and evidence history remain. External
steering never manufactures missing evidence or retroactively qualifies work.

Mission outcomes and current qualification follow these rules:

- `completed` requires a quiescent, reconciled boundary, not just passing
  requirement evidence. Stop new mission dispatch and reconcile all outstanding mission effects,
  including optional work, merges, deferred external actions and cleanup. Confirm that relevant workers have
  terminated, their authority is revoked, no mission effect is unresolved, no
  required observation or regression/containment obligation remains open, and
  all mandatory completion predicates pass against the current applicable
  revision. Retire unused optional work without concealing its effects. Under
  the supported single integration authority, record the revision, evidence
  snapshot and terminal completion atomically with the checked local guards;
  if external state or authority is uncertain, withhold completion. The initial
  profile deliberately requires all outstanding mission effects reconciled,
  rather than classifying some unresolved effects as harmless.
- Keep the historical outcome at its revision separate from current
  qualification (valid, invalidated or unknown, with reason and evidence).
  Later changes or discovered defects can invalidate a legitimately completed
  mission's qualification. An undiscovered pre-completion effect is an
  invariant violation, not legitimate completion; explicitly mark the claim
  unjustified, retain the original event for audit, and withdraw current
  qualification. Never silently continue reporting success.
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
independent conformance evidence from its protected evaluator, not evidence
manufactured by the successor, replays retained workflow fixtures, and starts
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
