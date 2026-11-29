# Rockforge

**An autonomous software engineering factory for sustained, unattended,
evidence-driven project delivery.**

Rockforge will take a prepared software project, a bounded mission, and an
explicit operating policy, then coordinate coding agents through implementation,
testing, independent review, integration, and qualification. Rockstream 2 is the
first intended integration project. Rockforge should eventually build and
qualify its own successor using the same project interface.

**Status: F0 closed at design level; F1.0 baseline assessment is next.** The three outstanding
third-review dispositions have been accepted in a scoped technical follow-up,
and the owner directed closure. See the [review and closure record](docs/f0-review.md)
for the reviewed revision, review scope and remaining implementation evidence.
There is no working controller, configured agent service, or unattended
deployment yet. The commands and configuration described here are implementation
contracts, not available tools.

## What “fully automated” means

**Design upfront. Execute autonomously. Adapt within registered boundaries.**
Project preparation establishes product requirements, system architecture,
architectural decisions, interfaces, technology constraints, roadmap and
qualification criteria before mission admission. Rockforge owns execution
planning, architectural conformance, implementation, verification, review,
integration, qualification, diagnosis and recovery. It makes local engineering
choices and evidence-backed adjustments only within prepared boundaries;
it does not own product design or reconsider settled architecture.
The target is **zero required human interventions during sustained operation**,
not merely unattended execution of individual tasks. External parties may
optionally assess progress and steer the mission at checkpoints; silence means
continue under the existing mandate, never wait for approval.

The factory must actively recover or replan when work stalls, preserve project
knowledge across disposable agent sessions, and reach an honest terminal
outcome when progress is no longer possible within its authority or resources.
Mission outcomes remain `completed`, `blocked`, `budget_exhausted`, and
`cancelled`. Autonomy does not guarantee mission success or an unlimited supply
of external inputs.

Completion means the selected requirements have their required evidence. It does
not mean every imaginable software project can be completed, that tests prove
the absence of bugs, or that agents can manufacture missing customer evidence.
Credentials, compute, model access, and externally supplied requirements remain
inputs. Public releases and deployments require an explicit standing grant for
their destination and qualification rules; an implementation mission alone does
not grant that authority.

## Improve engineering as we deliver

Sustained unattended delivery remains the primary objective. A complementary
objective is to develop capabilities that make later authorized work easier,
cheaper or more reliable. Keep useful tests, reproducible failures, tools and
verified knowledge; investigate recurring bottlenecks and remove unnecessary
work before automating it. An improvement is compounding when it demonstrably
helps develop a distinct later capability, not merely when it is reused.

From F3, investigation and delivery reinforce one another within the existing
project loop, authority and budget. Rockforge can improve its own engineering
methods through qualified changes and simplify target implementations within
their prepared design and explicit adjustment grants. Findings that require
different product requirements, binding architecture or authority are proposals
for the project owner, not permission to execute a redesign.

See [engineering improvement in the design](DESIGN.md#engineering-improvement-and-compounding)
and [how to measure it](docs/implementation-plan.md#observe-and-test-compounding).

## Start small

The first useful release handles one registered GitHub repository, one ready task
at a time, one Codex adapter, and a separate review invocation. It runs on a
single macOS or Linux installation with SQLite and disposable Linux workers
(Podman Machine on macOS, rootless Podman on Linux). A small
deterministic controller owns task state and external actions. Agents propose
changes; independently collected evidence controls acceptance.

The preferred stack is Python, uv, Pydantic, Codex, SQLite, Git and Podman,
with Pydantic AI for bounded reasoning and oversight as those roles are
introduced. First evaluate direct Codex against a protected local task:
prefer App Server for programmatic lifecycle control, use the noninteractive
CLI as the simple baseline and fallback, and reuse native Goals where supported.
Symphony is reference material only, not an implementation dependency. Delegate
the inner engineering loop to the harness and build only missing factory
capabilities. Start with the smallest qualifying SQLite domain controller;
consider embedded DBOS only if the baseline exposes a durable-execution gap
that it can close with a net reduction in complexity. Rockforge and Rockwright
remain separate repositories and independent runtimes. See the
[F1.0 baseline and capability assessment](docs/implementation-plan.md#f10-baseline-and-capability-assessment)
and [technology decisions](DESIGN.md#3-technology-decisions).

## Read the proposal

| Document | Purpose |
| --- | --- |
| [Design](DESIGN.md) | Scope, architecture, task lifecycle, trust boundaries, recovery, and self-hosting |
| [Project contract](docs/project-contract.md) | The small interface a target repository supplies, with an illustrative configuration |
| [Implementation plan](docs/implementation-plan.md) | Runnable increments, acceptance tests, adoption decisions, and the first Rockstream integration |
| [References](docs/references.md) | Primary sources and the limits of the conclusions drawn from them |
| [F0 review record](docs/f0-review.md) | Conditional review, proposed dispositions and closure criteria |
| [Contributor guidance](AGENTS.md) | How to implement this design without expanding it into a platform prematurely |

The design is the initial architectural decision record. The implementation plan
is the sole authority for delivery order. Project requirements stay in their
own repositories; Rockforge does not maintain a second database-specific roadmap
or implement domain-specific correctness oracles.

## Intended operating loop

1. Reconcile persisted work and external effects.
2. Select a ready task within the registered mission and resource envelope.
3. Run a bounded coding attempt in an isolated standalone clone.
4. Reconstruct and independently verify the candidate against the protected baseline.
5. Publish/update the owned candidate PR and collect required CI (excluding the final gate).
6. Obtain independent review, emit the trusted gate check and integrate through protected GitHub rules.
7. Recheck the resulting revision and unlock eligible dependent work.

Later increments add autonomous execution planning and recovery, evidence-based
adjustments within prepared architectural boundaries, persistent project
knowledge, optional nonblocking
checkpoints, and controlled upgrades. Distinct [agent roles](DESIGN.md#agent-roles-and-mission-oversight)
include a project director that steers the mission and independent mission
assurance that challenges drift; both remain inside deterministic policy. Each addition must improve real project
delivery. Running more agents, generating more code, or closing more issues is
not itself progress.

The [autonomy qualification ladder](docs/implementation-plan.md#7-sustained-autonomy-qualification)
adds 24-hour, 7-day, 30-day, and 90-day unattended trials and ongoing
qualification after controlled upgrades. These are evidence windows, not a
forecast or claims of existing reliability. Safe recovery and useful accepted
work, not uptime alone, are required.

## What makes sustained autonomy credible

The [project constitution](DESIGN.md#project-constitution-and-delegated-decisions)
separates prepared requirements and binding design decisions from delegated
implementation choices, bounded adjustments and execution sequencing. Unresolved
design conflicts are reported with evidence; independent authorized work continues.
Independent [verification assurance](DESIGN.md#verification-assurance) tests
whether the checkers detect wrong implementations, not just whether they run.
A small [organizational evaluation laboratory](docs/implementation-plan.md#8-organizational-evaluation-laboratory)
exercises misleading plans, architectural dead ends, correlated review
failures, stale knowledge, resource pressure and operational disruption.
The factory can compare and improve role/model configurations through
qualified evidence, while budgets, root authority and protected requirements
remain outside its discretion. These are staged design requirements, not
implemented capabilities.

## License

[Apache License 2.0](LICENSE).
