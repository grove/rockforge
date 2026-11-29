# Implementation plan

Status: proposed. F0 is this design package; F1 onward is unimplemented. Gate
names describe evidence to obtain, not configured capabilities or a delivery
forecast. Start with the next runnable behavior, and keep each implementation PR
focused on one behavior and its meaningful failure cases.

## 1. Delivery order

| Gate | Runnable outcome | Required evidence before claiming the outcome |
| --- | --- | --- |
| **F0 — Contract** | A coherent mission, controller design, project contract, and bounded backlog | Consistent authority, state ownership, acceptance, and failure rules; parseable example; independent design review |
| **F1 — Bounded worker** | One prepared task produces a candidate and independently executed checks in a disposable repository | Clean bootstrap, pinned Codex adapter, resource limits, durable attempt state, cancellation, controller restart, stale-result rejection, and worker isolation; no GitHub integration yet |
| **F2 — Unattended integration** | One registered ready issue reaches a checked merge and post-merge observation without human intervention | Separate agent review, protected baseline, real GitHub rule preflight, head/base races, missing/forged checks, ambiguous writes, bounded repairs and spending, and restore/reconciliation tests |
| **F3 — Bounded mission** | A small dependency graph is planned, implemented, and evaluated against its requirements | Coverage review; no duplicate dispatch; acceptance changes follow the old policy; bounded decisions and repairs; missing evidence blocks qualification; dependency tasks unlock only on valid evidence |
| **F4 — Reuse and sustained operation** | Rockstream and a second, unrelated project complete bounded missions using the same core | Project isolation, recovery from service outages, consistent backups, declared unattended trial, no domain-specific branches in the controller, and measured throughput/cost; limited concurrency only if it helps |
| **F5 — Controlled self-hosting** | Rockforge builds, qualifies, and activates a successor through a protected supervisor | Privileged credentials/enforcement outside the successor; frozen conformance/negative fixtures, canary evidence, single-owner handoff, compatible state migration, rollback, and rejection of unauthorized privileged requests |

F2 is the first useful release. Use it for real eligible tasks before building
the broader planner. Rockforge can develop its own source through F2 PRs; F5 is
the later authority to activate a successor. Public artifact publication and
production deployment are additional scoped capabilities, not implied by these
development gates.

## 2. First implementation backlog

These are work packages to turn into small issues, not a fixed staffing plan.

| ID | Scope | Dependencies | Concrete acceptance |
| --- | --- | --- | --- |
| F1.1 | Typed project/task/result records, TOML validation, and canonical bootstrap/test entry points | F0 | A tiny complete prepared-task fixture loads; invalid versions, escaping paths, unknown fields, and empty acceptance are rejected; clean supported Linux setup is reproducible |
| F1.2 | SQLite task/attempt/effect records and reconciliation loop | F1.1 | A stopped controller reopens state; claims and reservations are atomic; no transaction spans an agent call; stale attempts cannot submit results |
| F1.3 | Disposable worker launcher and one Codex adapter | F1.2 | A small real patch is captured; malformed output, prompts for unauthorized tools, timeout, cancellation, and orphan processes produce bounded outcomes |
| F1.4 | Independent test execution and retained evidence | F1.3 | A deliberately bad patch fails the pinned check even when its own tests/report claim success; logs and exit status bind to the candidate |
| F2.1 | GitHub publication and effect reconciliation | F1.4 | One owned branch/PR after a lost response and restart; changed remote state is reconciled; no blanket retries of ambiguous writes |
| F2.2 | Separate review and repair loop | F2.1 | Review names the exact head/base/policy revision; changes invalidate it; a known defect is repaired or blocked within the original budget |
| F2.3 | Protected integration and post-merge observation | F2.2 | Real head/base races reject stale acceptance; skipped, missing, and wrong-source checks do not pass; actual merged tree and follow-up checks are verified |
| F2.4 | Operational qualification of the first release | F2.3 | Restore an older backup with the old installation fenced; reconstruct later effects/usage or block; metering limits, isolation, and exhausted-budget behavior verified; run one real eligible project task unattended |

Durability, isolation, and resource limits are part of the first runner. They are
not deferred until after agents have write authority. F1 can use a fake agent for
fast failure tests, but its adapter acceptance also requires a real bounded
invocation. F2's integration behavior requires a disposable GitHub repository
with the actual intended rules; a mocked API alone cannot establish it.

## 3. Bootstrap and deployment

Build F1/F2 with coding agents through ordinary focused PRs, using the currently
available development environment. Initial local verification does not claim an
unattended service exists. Once F2 passes, the installed version can work on
eligible Rockforge and Rockstream tasks without manual dispatch.

The first supported installation consists of a dedicated Linux environment,
Python application, local persistent SQLite/evidence directory, OS service
supervisor, and disposable rootless worker runtime. Keep the controller under
its own service identity and use short transactions and periodic reconciliation.
A status command reports ready/running/blocked work, current candidates, remaining
budget, incomplete effects, and the last successful evidence/backup. A web UI is
unnecessary for the initial operator.

Before a live mission, provisioning must establish:

- Registered mission/acceptance revisions and a finite resource allowance.
- Model access with documented metering/enforcement limits, pinned tool image,
  allowed network, and required test services.
- GitHub App credentials, effective branch rules, trusted gate source, and any
  distinct reviewer identity needed by existing repository policy.
- Persistent state, consistent off-host backups, cleanup reserve, and a stop
  mechanism outside agent control.

These are installation inputs, not conversational approvals for each task.
Missing inputs produce explicit admission failures. Store no secrets in Git.
Creating this design PR does not supply or activate any of them.

## 4. Qualify the controller with failures

Use a small fixed conformance corpus from F1 onward. Add failures when their
corresponding behavior first exists; do not build a universal simulator.

| Failure | Required observed behavior |
| --- | --- |
| Controller dies after reserving a task or while a job runs | Reconcile the job, retain budget/attempt identity, and prevent duplicate acceptance |
| Old job returns after cancellation or reassignment | Reject its generation; confirm it cannot publish or merge |
| Agent writes “all tests passed” while a required check fails | Record the real failure and refuse integration |
| Patch edits its required checker or an issue requests broader access | Old registered policy still applies; no privilege escalation |
| GitHub creates a PR or merges but the response is lost | Recover the existing outcome by identity before taking another action |
| Cancellation or a deadline occurs while a merge result is unknown | Stop new work, retain the effect, and report a blocker until the actual outcome is reconciled |
| Restored state predates completed work or charges | Reconstruct owned effects and consumption before dispatch; uncertainty cannot restore the old allowance |
| PR head or target branch advances after checking | Server-side protection rejects stale integration; recheck the new candidate |
| CI result is skipped, absent, stale, or from an unexpected source | Aggregate acceptance stays nonpassing |
| Model service is down, usage is missing, or budget is exhausted | Bounded retry or stop, with reservations and unknown cost retained |
| A regression appears after merge | Freeze the affected path and create a checked repair/revert task |
| A mission has an unmet requirement or unavailable external evidence | Remain incomplete with a specific blocker, regardless of issue closure |
| A self-upgrade corrupts state or broadens policy | Do not activate; retain the incumbent and its authority limits |

Also test the gate itself: removing a necessary check, inventing a passing
artifact, or accepting a stale review must be detected. Log redaction and artifact
retention should be tested with synthetic secrets, never real credentials.

## 5. Rockstream as the first integration project

Start from its current authoritative plan and one already-ready, bounded task.
Check actual prerequisites and review policy at registration; this design does
not declare a Rockstream gate passed. The
[example configuration](../examples/rockstream.project.toml) shows how to reference
the existing documents without copying their roadmap here.

The first trial should exercise a useful semantic or verification improvement
with an independent expected result. Advance to G1 and durable-path tasks only
when their real dependencies and resource prerequisites are available. The
factory consumes Rockstream's SQL oracle, models, and cloud evidence; it does
not reimplement them or downgrade requirements it cannot currently run.

Do not make factory development a new prerequisite for all Rockstream work.
Existing agent workflows can continue while Rockforge's small loop is built.
Conversely, freeze the factory scope if tooling work consumes the effort meant
for shipping the target project. Track time and spend on the factory separately
from time and spend on its customers.

For F4, add a small unrelated library or application with different build/test
commands. Success requires using the same controller and contract without
hard-coded Rockstream branches. Concurrent multi-project execution and tenant
isolation remain outside this first portability demonstration.

## 6. Measure before expanding

Track accepted useful changes per unit time, first-pass acceptance, repair and
revert rates, escaped defects, queue/CI/review time, recovery outcomes, evidence
backlog, and total cost per accepted task. Count failed and abandoned attempts.
Freeze task definitions during a trial so splitting tasks cannot inflate apparent
throughput. Include independent acceptance quality in every performance result.

Use a bounded unattended trial after F2, for example seven days or the earlier
budget limit, with fault cases and success criteria fixed in advance. Seven days
is an observation window, not a promise to finish the factory or Rockstream.
Forecast later work only from actual accepted throughput and remaining dependency
risks.

Adopt MAF only after the comparison in the design demonstrates a benefit. Add
Durable Task/Temporal for a real orchestration/deployment requirement; add a
second model adapter for measured quality, availability, or cost needs; increase
concurrency when review and CI keep up. Persisted waiting states alone do not
justify a distributed scheduler. No gate requires adopting those technologies.
