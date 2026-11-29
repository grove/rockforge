# Project contract

Status: proposed v1. The example is valid TOML, but no loader or runner is
implemented yet. This contract describes a small registered project, not a
general workflow language.

## 1. What the project supplies

| Input | Required meaning |
| --- | --- |
| Mission | A finite target, mandatory outcomes, exclusions, and completion criteria |
| Instructions | Build conventions and how to navigate the repository |
| Architecture | Binding contracts, compatibility promises, and permitted alternatives |
| Roadmap | Work dependencies and the requirements each task advances |
| Acceptance | Executable checks or explicit external evidence for each mandatory outcome |
| Environment requirements | Toolchain, services, resource needs, and reproducible setup |

Existing documents can fill these roles; a repository does not need a new
`MISSION.md` if its existing plan states the mission adequately. Avoid copying
the same requirements into competing Markdown and YAML roadmaps. A small task
record references the authoritative source and captures the executable acceptance
criteria for its particular revision.

Registration pins a commit and validates the project file, referenced paths,
environment, acceptance commands, allowed repository, and installation policy.
It records the repository's stable GitHub ID as well as its name. Credentials
are resolved from installation-owned handles, never committed to the project.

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

| Section | v1 fields and interpretation |
| --- | --- |
| Root | `schema_version = 1`; reject unknown versions and unknown fields |
| `project` | `id`, `repository`, `target_branch`; identifiers must match the installation's permitted repository |
| `mission` | `document`, `target`; the target must resolve to a bounded requirement set |
| `documents` | `instructions`, `architecture`, `qualification`; repository-relative file references |
| `execution` | Positive integer concurrency, timeout, and attempt limits, capped by installation policy |
| `checks.<id>` | Nonempty `argv` array and positive `timeout_seconds`; executable recipes, not shell interpolation |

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

Registration establishes the scope of autonomous architectural decisions,
permitted experiment alternatives, requirements that cannot be relaxed, and
the external inputs and standing resource envelope. Record a compact
[project constitution](../DESIGN.md#project-constitution-and-delegated-decisions)
classifying mandatory outcomes, immutable constraints, delegated product-target
ranges, architectural choices and roadmap/implementation discretion. F1 accepts
a prepared classification; F3 adds revision-bound delegated change proposals
with independent review, preserved obligations and affected-evidence
invalidation. An unknown or contradictory classification is not an authority
grant. Reuse referenced project documents; do not require a new TOML schema
or duplicate their requirements. Initial F1/F2 missions
may use a prepared task set. F3 admits planner-generated tasks, recovery and
replanning through the same validated admission path; the authority boundary
does not expand with autonomy.

At F3 a mission also has a predeclared progress/recovery policy and optional
checkpoint cadence or milestone triggers. These are versioned registration
records, not new mandatory v1 TOML fields. A checkpoint report is a projection
of durable evidence, not an approval request. No response means continue under
the incumbent mandate. Only authenticated steering under installation policy
may revise authorized scope or priorities. Revisions must name the base
mission/policy, preserve history and consumption, and invalidate affected
evidence. No task, agent or external issue comment can change those permissions.

The handoff for a replacement agent references the current requirement
frontier, source/contract revisions, decisions, failed attempts and
counterexamples, accepted evidence, and unresolved findings. Distinguish
observations from hypotheses; retain provenance and invalidate obsolete claims.
Do not require conversational continuity.

## 3. Task and agent interfaces

Keep two small schemas implemented as validated application records:

**Task specification:** ID and mission requirement IDs; source/contract revision;
objective and exclusions; prerequisite task IDs; owning paths/interfaces; risk;
acceptance cases and required check IDs; allowed decision alternatives;
compatibility/resource effects; and the shared attempt/time/spend allowance,
including persisted deadlines for active phases and external waits.

**Agent result:** task and attempt IDs; status (`candidate`, `blocked`, or `failed`);
candidate commit reference; summary; diagnostic commands/results; unresolved
findings; and artifact references. Reject a stale attempt, malformed result, or
unknown status. Agent output cannot include an effective `merge`, `approved`, or
`release` instruction.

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

## 5. Evolving a registered project

Ordinary patches may update implementation docs and add tests. Autonomous
recovery and replanning retain all mandatory obligations and the original
resource consumption; a stalled task is not permission to weaken the project
contract. A changed mission,
required suite, protected oracle, workflow, or recipe creates a proposed contract
revision. It cannot retroactively qualify the patch that changed it. Use the
separate acceptance-change workflow in [the design](../DESIGN.md#4-project-contract-and-authority),
or leave that work blocked while the initial frozen-contract profile applies.

There is no cross-project plugin API in v1. Add a field or adapter only when a
second real project needs it. Rockstream correctness logic stays in Rockstream;
another project supplies its own equivalent acceptance evidence.
