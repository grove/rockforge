# F0 independent review and closure record

Status: **PASS — F0 closed.** Independent follow-up accepted all eleven
findings on the corrected design revision. F1.1 is the next work package.
This is design qualification only; no runtime or autonomy qualification is claimed.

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

## F0 closure criteria — satisfied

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

F1.1 may proceed. No runtime tests, provider compatibility, hard dollar cap,
GitHub rule enforcement or A-gate qualification are established by F0.
