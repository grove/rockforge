# F0 independent review and closure record

Current status: **F0 CLOSED — design-level closure of the recorded review
findings.** The three targeted third-review corrections and the residual
R2-M1/R2-M2 dispositions are accepted in the scoped follow-up below. The
owner directed closure on the current design baseline. F1.1 may proceed.
Earlier independent verdicts remain historical evidence at their exact
revisions; this is not a new independent audit of the entire current design.
No runtime or autonomy qualification is claimed.

## Review provenance

The project owner supplied an independent F0 review following PR #3. It
reported a conditional pass with five high-severity findings, four
medium-severity findings and two scope/governance observations. The
reviewer reported successful Python TOML parsing and no broken relative
links or anchors. The initial transcript did not explicitly identify the
reviewed commit; the subsequent independent follow-up confirmed both exact
revisions:

- Initial reviewed revision: [`b046c6d832837de3d5ff8876fd034b5b9247e19c`](https://github.com/grove/rockforge/commit/b046c6d832837de3d5ff8876fd034b5b9247e19c), merge of PR #3.
- Corrected revision reviewed: [`3e735cba5b8ebf5d49b9723e45829c0449cdeec9`](https://github.com/grove/rockforge/commit/3e735cba5b8ebf5d49b9723e45829c0449cdeec9), merge of [PR #4](https://github.com/grove/rockforge/pull/4), containing correction commit `b4fe732`.

The project owner supplied the independent follow-up review on 2026-11-29.
Its recorded verdict was **PASS (All F0 Findings Closed — Ready to Close F0
and Begin F1.1)**. The reviewer found no new high- or medium-severity
contradictions, accepted all eleven dispositions, reported a successful
Python `tomllib.load` of `examples/rockstream.project.toml`, and verified
zero broken relative links or missing heading anchors across all seven
Markdown files. A stale-terminology sweep found no contradictory leftovers
concerning mounted worktrees, blanket administration prohibition or F1
constitution machinery. These are reported independent review results,
not a claim that the author of this closure record ran those commands.

The review endorsed the deterministic Python/SQLite controller, effect
journal, isolated workers, explicit trust boundaries, technology restraint
and separate implementation/autonomy gates. Preserve these decisions.
The findings are paraphrased from the supplied reviews. All design
dispositions below were independently accepted and closed on the corrected
revision. Their implementation evidence remains to be obtained.

## Finding dispositions

| ID | Finding | Accepted design disposition | Implementation evidence still required |
| --- | --- | --- | --- |
| H1 | Candidate-controlled scripts and transitive inputs | Protected paths/digests, pinned recipe, separate supplemental tests, trusted observations and external oracle where needed | F1.4 negative controls and fake-success rejection |
| H2 | Incomplete lifecycle and orthogonal states | Mission, task, attempt, effect and composable restrictions, guards, cancellation, waiting, retry and reopen | F1.2 transition/crash conformance |
| H3 | Verify/review/publish ordering contradiction | Local gate, candidate PR, CI excluding final gate, exact-candidate independent review, trusted gate/merge, observation | F2.1–F2.3 integration ordering and stale-evidence tests |
| H4 | Shared Git worktree metadata | Standalone clones/exports, sanitized bounded patch, fresh controller-owned reconstruction | F1.3 isolation and extraction |
| H5 | Raw credentials, egress and spend exposure | Thin installation-owned gateway, revocable job capability, no direct egress, offline verification; compatibility and exposure bound demonstrated before admission | F1.3 actual CLI/runtime spike; F2.4 operational metering; unsupported boundary blocks |
| M1 | Underspecified configuration and records | Exact TOML keys, local/GitHub profiles, minimal installation/registration/check/task/attempt records and fixture | F1.1 schema/admission tests |
| M2 | Permissions, approvals and branch identity | Initial zero-required-PR-approval profile with independent review gate; distinct reviewer if required and tested; read-only rule access; stable owned branch/PR | F2.1–F2.3 real rule/permission/identity tests |
| M3 | Launch race and database/evidence backup | Persist runtime name/labels before launch; fsync immutable evidence before DB reference; DB snapshot then evidence copy with GC exclusion | F1.2/F2.4 crash/restore tests |
| M4 | Post-merge observation failure conflation | Persist merged identity, bounded transient re-observation, confirmed regression and linked containment/requalification | F2.3 observation/recovery tests |
| S1 | Premature constitution machinery | F1 static requirements/checks/paths/limits; full delegation F3 | F1.1 minimal local fixture and override rejection |
| S2 | Role duplication and correlated reasoning | Existing non-author review plus harness, not a ninth role; measure same-model correlated misses | F3.5 independently scored drift cases |

See [design](../DESIGN.md), [project contract](project-contract.md), and
[implementation plan](implementation-plan.md) for normative contracts and
acceptance. This record is a disposition index, not a second roadmap.

## First review closure criteria — satisfied on reviewed revision

- [x] Independent follow-up accepted H1–H5, M1–M4 and S1–S2, with no
  reopened findings or new high-/medium-severity contradictions.
- [x] Initial and corrected revisions identified and review verdict recorded
  above.
- [x] Reviewer reported valid TOML and zero broken relative Markdown links
  or heading anchors on the corrected revision.
- [x] Reviewer confirmed minimal local-only F1.1 scope, and F1.3 gateway
  compatibility and F1.4 protected verification as blocking implementation
  acceptance conditions.
- [x] Independent follow-up PASS recorded. F0 is closed.

## Non-blocking follow-up

The reviewer identified one implementation refinement in addition to recording
closure: persist explicit sub-phases and evidence checkpoints within
`checking` for F2.1/F2.2, so a restart or resume from `waiting` cannot bypass
local verification before publication or repeat an already-valid stage.
The [task lifecycle](../DESIGN.md#one-task-through-the-system) and
[implementation backlog](implementation-plan.md#2-first-implementation-backlog)
record this requirement. It is not a new F0 blocker.

At the time of the first follow-up, F1.1 was ready to proceed. No runtime
tests, provider compatibility, hard dollar cap, GitHub rule enforcement or
A-gate qualification were established by that review.

## Second independent review

The project owner supplied a separate independent F0 technical assessment,
dated 2026-11-29, at
[`d0d1f985ee2004529b1a3cc7141203304610bde7`](https://github.com/grove/rockforge/commit/d0d1f985ee2004529b1a3cc7141203304610bde7),
the merge of [PR #5](https://github.com/grove/rockforge/pull/5).
The verdict was **CONDITIONAL PASS**, with two high and four medium findings,
no requested architecture changes and no additional F3–F5 blockers. The
review affirmed the prior eleven dispositions' architectural direction but
identified narrower enforceability gaps. The earlier PASS is not erased or
presented as acceptance of the new findings.

The reviewer reported successful Python `tomllib` parsing verified against
the example's Git blob, 41 relative Markdown links checked across seven
documents with no missing paths/anchors, and exact review provenance. No
controller, live isolation, provider compatibility, GitHub protections,
Rockstream or autonomy qualification was tested. No repository state was
changed by the reviewer. These are reported review results, not new command
execution by the author of this record.

### Proposed second-review dispositions

IDs below are scoped to the second review; the first review's H1–H5,
M1–M4 and S1–S2 remain historical.

| ID | Severity | Finding | Proposed disposition | Resolve before / demonstrate during |
| --- | --- | --- | --- | --- |
| R2-H1 | High | Completion with unresolved effects | Quiescent reconciled completion guard, distinct current qualification and persistent observation/containment obligations | F1.2 / F1.2, F2.3 |
| R2-H2 | High | Commit-level gate is not exact merge authority | Enforce PR-only, exclusive controller integration, no bypass, coordinated rule changes and single-use local authorization serialized with cancellation/invalidation | F2.1 / F2.3 |
| R2-M1 | Medium | Missing requirement completion predicate | Fixed all-of predicate with required checks/observations; distinguish task, local candidate and integrated qualification | F1.1 / F1.1 |
| R2-M2 | Medium | Verification assurance floor | Mandatory trust assumption and claim scope per check; independent external observation where interference threatens mandatory evidence | F1.1 record / F1.4 enforcement |
| R2-M3 | Medium | Total billable exposure | Admission reservation across every relevant service and triggered charge; reject unknown/unbounded strict exposure | F1.3 / F1.3, F2.4 |
| R2-M4 | Medium | CI identity | Distinct B/H/T/C/tested tree/M identities, verified supported head or synthetic merge execution, actual merged observations | F2.2 / F2.2–F2.3 |

The third independent review below records the later assessment of these
dispositions. The second review's corrections alone did not establish runtime
evidence. Implementation tests belong to their respective gates, not to F0.


## Third independent review

The project owner supplied a separate independent review dated 2026-11-29,
on [`ea457caa33ec30286f66d5fd156e20c52857ca6d`](https://github.com/grove/rockforge/commit/ea457caa33ec30286f66d5fd156e20c52857ca6d),
merge of [PR #6](https://github.com/grove/rockforge/pull/6). Verdict:
**CONDITIONAL PASS** — fundamental architecture endorsed, three targeted
contract corrections required (one high, two medium). No F3–F5 redesign
or broad implementation delay requested.

### Second-review dispositions assessed at PR #6

| ID | Independent verdict | Remaining issue |
| --- | --- | --- |
| R2-H1 | Accepted / design closed | Quiescent completion and persistent obligations adequate |
| R2-H2 | Accepted / design closed | Single-use exact authorization and exclusive authority adequate |
| R2-M1 | Partially accepted | Incremental task/dependency predicates; see R3-M1 |
| R2-M2 | Partially accepted | Approved semantic mapping/current evidence; see R3-M2 |
| R2-M3 | Accepted / design closed | Total billable exposure and uncertainty addressed |
| R2-M4 | Accepted / design closed | Verified CI and merge revision identities addressed |

The reviewer reported all seven Markdown files inspected, 46 relative links
checked with zero missing files/anchors, and valid Python `tomllib` parsing
of the example verified against blob `b1d97d57fef3d60664eae95e67b1976a4592ce56`.
These are reported independent checks on that revision, not new executions
by the author of this record. No controller, gateway/isolation, live GitHub
rule enforcement or Rockstream qualification was tested.

### Proposed third-review dispositions

| ID | Severity | Finding | Proposed correction | Resolve before / demonstrate during |
| --- | --- | --- | --- | --- |
| R3-H1 | High | Candidate publication can trigger privileged code before review; merge may trigger unauthorized release/deployment | Frozen restricted downstream-effect profile, action-specific preflight, disposable unprivileged CI, explicit trust/destination/artifact boundaries, refuse unknown/excessive effects even for PR-only fallback | F2.1 remote publication / F2.1–F2.3 |
| R3-M1 | Medium | Full requirement checks can deadlock incremental tasks | Static approved incremental task acceptance, capability prerequisite and full all-of predicates; preserve mandatory coverage and established regression floor | F1.1 final records / F1.1, F3.1 |
| R3-M2 | Medium | Semantic adequacy and current evidence selection underspecified | Installation-approved frozen claim/evidence/producer/trust mapping; deterministic effective verdict; unresolved same-identity failure blocks even after later pass; explicit independent resolution | F1.1 final records / F1.1, F1.4 |

The normative changes are in [DESIGN.md](../DESIGN.md) and
[project-contract.md](project-contract.md). The
[implementation plan](implementation-plan.md) includes all five non-blocking
conformance recommendations (successor mission fences, in-flight model
accounting after worker stop, merge dispatch invalidation race, dependent
work invalidation and protected successor/broker evaluation), plus tests
for the three findings.

### Third-review closure checklist (historical)

The third review required acceptance of R3-H1, R3-M1 and R3-M2 against
the corrected revision, closure of the residual R2-M1/R2-M2 dispositions,
and verification of the normative contracts and conformance cases. At that
point F1.1 bootstrap could proceed but the final schema and remote
publication contract dispositions remained pending.

## Scoped follow-up and F0 closure

Date: 2026-11-29. Reviewed baseline:
[`a98fe051dee08bad9bc0d246ecc839f99ee5e0ab`](https://github.com/grove/rockforge/commit/a98fe051dee08bad9bc0d246ecc839f99ee5e0ab),
the merge of [PR #11](https://github.com/grove/rockforge/pull/11), which
includes the third-review corrections from [PR #7](https://github.com/grove/rockforge/pull/7).
The owner requested F0 closure after approving the revised technology
direction. This follow-up was performed by ChatGPT, reviewing the outstanding
third-review dispositions against the current normative documents and checking
their associated implementation-gate tests. ChatGPT also authored the
macOS and technology-stack changes in PRs #10/#11 in this conversation;
the assessment of those changes is a consistency check, not independent
approval of its own work. Do not represent this follow-up as a fresh,
independent whole-design review. The earlier independent reports remain the
provenance of the findings and accepted architecture.

**Scoped verdict: all three third-review design corrections accepted.**
No unresolved design disposition remains from the recorded reviews. The
owner-directed design gate is closed; runtime qualification remains separate.

| Finding | Follow-up assessment | Implementation evidence still required |
| --- | --- | --- |
| R3-H1 | Accepted. The [publication profile](project-contract.md#publication-and-downstream-effect-profile) requires a frozen, action-specific, installation-approved downstream-effect profile including recursive triggers, destinations, credentials, runners, caches and billable exposure. Unknown or excessive authority blocks even PR-only publication. The [integration pipeline](../DESIGN.md#6-integration-and-evidence) preflights every relevant triggering write and the merge, journals intent and preserves exact authorization. Unauthorized release/deployment is refused. | F2.1–F2.3: disposable repository, real effective rules and action-specific preflight; negative controls for unchanged privileged workflows, candidate CI credentials and unauthorized merge-triggered deployment. |
| R3-M1 (residual R2-M1) | Accepted. The [incremental acceptance contract](project-contract.md#incremental-acceptance-and-dependency-contracts) separates task acceptance, named capability prerequisites and full requirement all-of qualification; freezes incremental mappings, preserves mandatory coverage and established regressions, rejects stale evidence and forbids opportunistic deferral. The two-task A/B fixture explicitly demonstrates progress while the full requirement remains incomplete. | F1.1 pure predicate/registration tests; F1.2 persistence and invalidation; F3.1 approved decomposition and F3.3 dependent-work recovery. |
| R3-M2 (residual R2-M2) | Accepted. The [approved claim mapping](project-contract.md#minimal-controller-owned-f1-records), incremental acceptance section and [current evidence contract](project-contract.md#current-evidence-and-contradictory-observations) freeze claim/evidence/producer/trust identities and approval rationale, explicitly distinguish approval from semantic proof, preserve contradictory observations and require independent resolution rather than allowing a later pass to erase a failure. Protected verification enforces the registered assurance boundary. | F1.1 deterministic mapping/current-evidence tests; F1.2 atomic evidence invalidation; F1.4 protected real producer and negative controls, including forged success and pass/fail/pass. |

### Evidence and limits

- Inspected the current normative design, project contract and backlog for
  the three dispositions, and the existing five follow-up conformance
  cases. No weakening of the acceptance floor was found in the scoped
  review. The normative contracts are unchanged by this closure record.
- Checked 53 relative Markdown links/anchors across all seven Markdown
  files at the reviewed baseline; no missing targets or unbalanced fenced
  code blocks. The example TOML parsed using Python `tomllib.loads` after
  verifying its Git blob hash
  `b1d97d57fef3d60664eae95e67b1976a4592ce56` from the exact UTF-8 bytes.
  These checks establish document consistency and syntax, not correctness
  of an implementation.
- The current stack retains the domain-owned SQLite ledger and deterministic
  policy, narrow bounded Codex adapter, protected evidence and isolated
  Linux workers. DBOS is a candidate only: the comparative spike still
  requires independent review before adoption, including recovery,
  reservations, replay, fencing and cross-platform conformance. Pydantic
  AI reasoning roles remain staged at F3. macOS/Podman boundaries require
  actual per-profile evidence. These are planned tests, not verified
  interoperability, security or performance claims.
- No controller, gateway, real provider call, worker isolation, live
  GitHub rule enforcement, Rockstream qualification or autonomy trial was
  executed. No repository rules or authority grants were changed.

### Closure checklist

- [x] Accept R3-H1, R3-M1 and R3-M2 at design level against the recorded
  exact baseline.
- [x] Accept residual R2-M1/R2-M2 with the corresponding dispositions.
- [x] Verify normative contracts and planned conformance cases; retain
  review provenance, scope, verdict and implementation evidence obligations.
- [x] Record owner-directed closure and advance to F1.1 without relaxing
  implementation gates.

Start F1.1 (the next increment at the closure revision). The subsequent
[implementation plan](implementation-plan.md#f10-baseline-and-capability-assessment)
adds F1.0 before finalizing F1.1–F1.3; this does not reopen the recorded F0
findings or relax their implementation obligations. Prefer executable
conformance over further speculative
architecture expansion. Material changes to binding contracts still require
the applicable review; the scoped closure does not substitute for independent
review of changes authored by the follow-up reviewer or for runtime evidence.
