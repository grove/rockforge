# Working on Rockforge

Use [README.md](README.md) for orientation, the
[implementation plan](docs/implementation-plan.md) for delivery order and
the relevant sections of [DESIGN.md](DESIGN.md) and
[project contract](docs/project-contract.md) for binding requirements.

**Build only what is needed.** Check the existing behavior against the full
relevant acceptance criteria before editing. If already satisfied, report
the evidence and leave the code alone; partial or missing evidence is not
success. Eliminate work, simplify, reuse, then implement directly. Add no
speculative functionality, abstraction, dependency, option or agent role.
Justify extra machinery by a current obligation or demonstrated limitation,
including lifetime cost. Prefer clear names, simple interfaces and small useful
increments; make later changes easy rather than anticipating them. Remove
unrelated changes; stop when sufficient. Never weaken correctness, security,
independent checks or mandatory guarantees.

**Stage mechanisms, not guarantees.** Implement the smallest solution that
satisfies the current increment's full acceptance criteria. Do not introduce
later-gate behavior, states, schemas or extension points solely for future use.
F3–F5 implementation mechanisms are provisional; preserve their objectives and
binding architectural boundaries, but defer refinement until operational
evidence justifies it. When a simpler equivalent mechanism is demonstrated,
update the affected contracts and conformance tests in the same focused PR;
do not weaken guarantees or reopen F0 for speculative refinement.

- Follow the next runnable increment. F1 uses one qualified direct Codex
  integration, a small deterministic controller and SQLite; let Codex own
  its inner loop. Use the plan's F1.0 comparison; no Symphony dependency
  or second scheduler. DBOS is conditional; Pydantic AI reasoning enters F3.
- Enforce the design's isolation, pinned profiles, metering, protected
  acceptance and external-effect reconciliation rules. No agent may grant
  authority, access installation credentials, certify its own output or widen scope.
  Persist intent before external effects; reconcile uncertainty before retry.
- Use native macOS/Linux controllers and qualified disposable Linux workers.
  Never run candidate code in the controller or weaken isolation for convenience.
- Preserve the prepared design, mandatory evidence, task scope and resource
  limits. Diagnose blockers within the existing allowance and continue
  independent eligible work. No routine human approval; changes outside
  delegation need separate authority. Domain checks belong in Rockstream.
- Use an isolated branch and focused PR; respect protections and independent
  review. Reject unrelated features and speculative generality; ground bloat
  findings in concrete cases. Do not bypass checks or invent approval.
- Apply Ponytail (or equivalent scope review) to implemented changes before
  independent review and at F1/F2 qualification. Ground simplifications in
  concrete code and behavior; rerun applicable acceptance and negative tests.
  Prefer executable evidence over line-count or dependency-count targets.
  Reassess deferred mechanisms after real unattended F2 delivery; avoid
  standalone speculative design or documentation-cleanup cycles.
- Test the affected behavior and required negative/recovery cases, including
  real external semantics where mocks cannot establish them. Retain useful
  counterexamples. Report actual commands, versions, results and limitations;
  distinguish design, implemented F-gates and measured A-gates.
- Reuse existing records and review for improvements; measure benefit and
  upkeep before expanding. No separate improvement platform or delay to F1/F2.

No implementation test commands are registered here yet. For documentation
changes check links, configuration and consistency; add canonical commands
when F1 implements them, not CI that pretends a runtime exists.
