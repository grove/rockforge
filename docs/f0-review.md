# F0 independent review and closure record

Status: conditional pass; proposed corrective dispositions, independent
follow-up pending. F0 is not yet declared complete.

## Review provenance

The project owner supplied an independent F0 review following PR #3. It
reported a conditional pass with five high-severity findings, four
medium-severity findings and two scope/governance observations. The
reviewer reported successful Python TOML parsing and no broken relative
links or anchors. The transcript includes commands but no reviewed commit
SHA or command output. The correction baseline is main commit
`b046c6d832837de3d5ff8876fd034b5b9247e19c`, the merge of PR #3, not an assertion that the
review was performed at that exact SHA. Confirm the reviewed revision if
available and review the corrected revision before declaring F0 closed.

The review endorsed the deterministic Python/SQLite controller, effect
journal, isolated workers, explicit trust boundaries, technology restraint
and separate implementation/autonomy gates. Preserve these decisions.
The findings are paraphrased from the supplied review; the proposed
dispositions are not independent verification or implemented capabilities.

## Finding dispositions

| ID | Finding | Proposed design disposition | Implementation evidence |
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

## F0 closure criteria

- Independently review H1–H5, M1–M4, S1–S2 against the amended design; accept
  or reopen each disposition.
- Identify reviewed/corrected revisions and retain review evidence.
- Validate example TOML and documentation links/anchors on the corrected
  revision.
- Confirm minimal F1.1 scope and that gateway compatibility and protected
  verification are blocking implementation acceptance conditions, not
  assumed capabilities.
- Record independent follow-up verdict before declaring F0 passed. No runtime
  tests, provider compatibility, hard dollar cap, GitHub rule enforcement
  or A-gate qualification are claimed by this design correction.
