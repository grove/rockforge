# Rockforge design

Status: proposed, 2026-11-29. This document records the initial decisions. It
authorizes no deployment, repository rule change, cloud spend, or public release.

## 1. Mission and scope

Build a reusable system that can carry a sufficiently specified software project
through development without a person operating its normal feedback loop. Given
a registered repository, a finite mission, acceptance criteria, credentials, and
resource limits, Rockforge selects work, invokes agents, checks results, integrates
changes, repairs regressions, and evaluates completion.

The first useful product is **one existing, well-scoped task taken to an
independently checked merge without human intervention**. This is an intermediate
delivery, not a claim that autonomous project planning is solved. The subsequent
goal is the same loop over a dependency graph, including bounded investigation
of decisions and qualification of a named product profile.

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
affected mission. An unattended system must be able to finish with an honest
blocked result; it cannot guarantee that arbitrary requirements are satisfiable.

### Explicit non-goals for the first release

- A general workflow language, marketplace, or plugin discovery system.
- Multi-tenant hosting, distributed controllers, Kubernetes, or a web dashboard.
- A permanent organization of chatting agents or an LLM acting as scheduler.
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
only through registered model/test destinations.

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

## 10. Self-hosting and operational handoff

Rockforge may use its normal task loop to develop Rockforge as soon as it can
produce checked PRs. That is self-hosted development, not permission for a running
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
Only increase automation complexity when those observations justify it.
