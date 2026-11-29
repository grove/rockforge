# Primary references

Checked 2026-11-29. These sources inform the design; they are not evidence that
Rockforge has implemented or qualified any capability. Pin exact dependencies
and recheck their contracts during implementation. Product release labels do not
establish that every language integration has the same guarantees.

## Conditional durable execution and preferred reasoning

- [DBOS Python programming guide](https://docs.dbos.dev/python/programming-guide)
  documents embedded workflows, step checkpoints and local SQLite configuration.
  Local SQLite must be qualified for the supported single-host profile; the
  documentation recommends PostgreSQL for production.
- [DBOS workflow recovery](https://docs.dbos.dev/production/workflow-recovery)
  and [workflow semantics](https://docs.dbos.dev/python/tutorials/workflow-tutorial)
  explain replay and deterministic workflow control. Interrupted steps can run
  again; neither GitHub effects nor provider charges are exactly-once by virtue
  of a workflow checkpoint.
- [Pydantic AI agents](https://pydantic.dev/docs/ai/core-concepts/agent/)
  documents typed output, dependencies and tools.
- [Pydantic AI durable execution with DBOS](https://pydantic.dev/docs/ai/capabilities/durable_execution/dbos/)
  describes native integration, including the DBOSDurability capability and
  explicit workflow wrapping. Custom tool I/O still needs its own durability
  and reconciliation design. Pin and test the actual combination.

## Microsoft Agent Framework and durable execution

- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
  describes its agent and workflow building blocks. MAF is a credible integration
  option; the initial decision to defer it is about reducing duplicate machinery.
- [Workflow checkpoints](https://learn.microsoft.com/en-us/agent-framework/workflows/checkpoints)
  describe snapshots at workflow boundaries. Saving framework state does not
  preserve an arbitrary running subprocess or certify its Git changes.
- [Durable Extension](https://learn.microsoft.com/en-us/agent-framework/hosting/durable-extension)
  describes durable hosting options and integration constraints. Verify the
  published package, language, and backend actually selected before depending on
  a documented feature.
- [Durable Task programming model](https://learn.microsoft.com/en-us/azure/durable-task/common/programming-model-overview)
  explains replay and the need for idempotent activity effects. External writes
  still require application-level reconciliation.
- [Durable Task Scheduler](https://learn.microsoft.com/en-us/azure/durable-task/scheduler/durable-task-scheduler)
  distinguishes the managed service from the local emulator. The emulator is
  not a persistent production backend.

## Coding-agent orchestration

- [Codex platform integration guidance](https://developers.openai.com/blog/codex-as-a-platform)
  distinguishes bounded noninteractive CLI jobs from SDK and app-server
  integrations. F1.0 uses direct CLI as the simple baseline/fallback and
  qualifies App Server as the preferred integration candidate.
- [Codex noninteractive mode](https://developers.openai.com/codex/noninteractive)
  documents structured events and results. Final agent output is a report to
  validate, not acceptance evidence by itself. Installed CLI help was also
  inspected while preparing this proposal; the implementation must pin and test
  its own supported version.
- [Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)
  describes thread-scoped persistent objectives and continuation. Goals are a
  baseline candidate; they do not independently establish project-level
  acceptance, hard total spending bounds or crash-safe external effects.
- [Codex app-server](https://developers.openai.com/codex/app-server/)
  is the preferred direct integration candidate for structured lifecycle/session
  control. Inspect and pin the actual supported protocol and test the required
  behaviors; use the CLI if it is the simpler qualifying alternative.
- [OpenAI's Symphony announcement (2026-04-27)](https://openai.com/index/open-source-codex-orchestration-symphony/)
  explicitly says Symphony is a reference implementation and is not intended
  to be maintained as a standalone product. The
  [Symphony specification](https://github.com/openai/symphony/blob/main/SPEC.md)
  provides useful design patterns for dispatch, workspaces and reconciliation.
  It is reference material only: no Symphony dependency, fork, vendoring,
  running instance or integration spike. Rockforge qualifies the direct Codex
  integration and retains mission authority, durable domain state,
  independent acceptance and external-effect reconciliation.

## Planning feedback and scoped correction

- *Loops and Graphs: how to stop babysitting agents and only approve the last
  step (full course)* (article excerpt supplied by the project owner; original
  publication URL and author not provided; companion course linked in the
  excerpt: [Agent Layers](https://agent-layers.vercel.app/)). The useful design
  distinction is bounded correction within a unit versus evidence-backed
  changes to subsequent decomposition, with justified dependencies, targeted
  retries and consequence-based gates. Rockforge adapts these ideas in its
  existing planner, recovery and knowledge lifecycle rather than introducing
  a graph runtime, new approval stage or permanent learned rules. Safety
  ordering can exist without a data dependency; scoped findings are revisable;
  hard-to-reverse effects require standing authorization and qualification.
  This is practitioner guidance, not evidence of qualified factory behavior.
  The supplied excerpt, not the linked course, was used for this refinement.

## GitHub integration

- [Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
  covers up-to-date checks, review rules, and expected status-check sources.
- [Pull request API](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request)
  defines the expected head SHA and merge outcomes. It does not provide a
  cross-system transaction with Rockforge's state store.
- [Troubleshooting required checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)
  explains revision/source handling and skipped/neutral conclusions. Rockforge
  requires independently observed success for mandatory work.
- [Secure use of GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)
  motivates unprivileged candidate jobs, narrow credentials, and protecting
  privileged workflows from untrusted code.

## State and the first project

- [Appropriate uses for SQLite](https://www.sqlite.org/whentouse.html) and
  [SQLite online backup](https://www.sqlite.org/backup.html) support a single-host
  state store with consistent backups. This choice does not promise multi-host
  failover or safe concurrent access over a network filesystem.
- [Rockstream implementation plan](https://github.com/trickle-labs/rockstream2/blob/main/docs/planning/implementation-plan.md)
  and [qualification contract](https://github.com/trickle-labs/rockstream2/blob/main/docs/planning/qualification.md)
  remain authoritative for that project. Rockforge supplies orchestration,
  never a substitute for its domain evidence.
