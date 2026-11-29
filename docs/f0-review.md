# F0 independent review and closure record

Current status: **CONDITIONAL PASS — F0 reopened for six targeted
dispositions.** The earlier independent PASS on the PR #4 revision is
preserved below as historical design qualification. The second independent
review is recorded separately; the corrective design proposals await acceptance.
F1.1 can begin after its immediate contract dispositions are accepted.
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

These are proposed design corrections in
[DESIGN.md](../DESIGN.md), [project-contract.md](project-contract.md), and
[implementation-plan.md](implementation-plan.md), not independent acceptance
or runtime evidence. Record acceptance or reopening of each disposition.
F1.1 may start after the immediate completion-predicate and trust-assumption
contract corrections are accepted; accept the remaining design dispositions
before their affected gates. Close reopened F0 only after the six design
dispositions have been accepted. Implementation tests belong to their
respective gates, not to F0. Prefer executable invariant tests over further
speculative architecture expansion.
