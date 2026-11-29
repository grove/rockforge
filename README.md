# Rockforge

**A software factory for unattended, evidence-driven development.**

Rockforge will take a prepared software project, a bounded mission, and an
explicit operating policy, then coordinate coding agents through implementation,
testing, independent review, integration, and qualification. Rockstream 2 is the
first intended integration project. Rockforge should eventually build and
qualify its own successor using the same project interface.

**Status: proposed design. There is no working controller, configured agent
service, or unattended deployment in this repository yet.** The commands and
configuration described here are implementation contracts, not available tools.

## What “fully automated” means

After initial provisioning, an authorized mission needs no routine human task
dispatch, code review, approval, or milestone promotion. The system must also
handle interruption, failed checks, exhausted budgets, and unresolved decisions
without waiting indefinitely for a chat reply. Its terminal outcomes are
`completed`, `blocked`, `budget_exhausted`, and `cancelled`.

Completion means the selected requirements have their required evidence. It does
not mean every imaginable software project can be completed, that tests prove
the absence of bugs, or that agents can manufacture missing customer evidence.
Credentials, compute, model access, and externally supplied requirements remain
inputs. Public releases and deployments require an explicit standing grant for
their destination and qualification rules; an implementation mission alone does
not grant that authority.

## Start small

The first useful release handles one registered GitHub repository, one ready task
at a time, one Codex adapter, and a separate review invocation. It runs on a
single Linux installation with SQLite and disposable isolated workers. A small
deterministic controller owns task state and external actions. Agents propose
changes; independently collected evidence controls acceptance.

Microsoft Agent Framework is a candidate integration, not a required dependency
of the first release. Durable Task, Temporal, additional agent providers, and
distributed scheduling must solve a demonstrated problem before adoption.
The [design](DESIGN.md#3-technology-decisions) explains this choice and its
tradeoffs.

## Read the proposal

| Document | Purpose |
| --- | --- |
| [Design](DESIGN.md) | Scope, architecture, task lifecycle, trust boundaries, recovery, and self-hosting |
| [Project contract](docs/project-contract.md) | The small interface a target repository supplies, with an illustrative configuration |
| [Implementation plan](docs/implementation-plan.md) | Runnable increments, acceptance tests, adoption decisions, and the first Rockstream integration |
| [References](docs/references.md) | Primary sources and the limits of the conclusions drawn from them |
| [Contributor guidance](AGENTS.md) | How to implement this design without expanding it into a platform prematurely |

The design is the initial architectural decision record. The implementation plan
is the sole authority for delivery order. Project requirements stay in their
own repositories; Rockforge does not maintain a second database-specific roadmap
or implement domain-specific correctness oracles.

## Intended operating loop

1. Reconcile persisted work and external effects.
2. Select a ready task within the registered mission and resource envelope.
3. Run a bounded coding attempt in an isolated workspace.
4. Verify the candidate independently and obtain a separate agent review.
5. Integrate the checked candidate through protected GitHub rules.
6. Recheck the resulting revision and unlock eligible dependent work.

Later increments add bounded planning, evidence-based decisions, qualification,
and controlled upgrades. Each addition must improve real project delivery.
Running more agents, generating more code, or closing more issues is not itself
progress.

## License

[Apache License 2.0](LICENSE).
