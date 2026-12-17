# Process Learnings

This is the durable evidence record for changes to Processed Beef. Runtime
skills contain only current policy; this file preserves why policy changed.

For every behavioral process change, add or amend one entry with:

- **Observed problem** - the specific bad outcome, separated from hypotheses.
- **Contributing mechanism** - the part of Processed Beef believed to have
  contributed, without excluding agent, model, host, or product causes.
- **Change and rationale** - the smallest change made and why it should help.
- **Status** - observed result, unresolved hypothesis, or a link to the newer
  learning that supersedes it.

Keep stable learning IDs. Do not delete a superseded learning or rewrite a
hypothesis as a fact.

## L001 - Establish A Verifiable Delegation Baseline

- **Evidence:** `5ae8c66`; `tests/behavioral.md` Scenarios 1-3.
- **Observed problem:** Without explicit role guidance, agents skipped setup,
  guessed ambiguous brief semantics, proposed parallel work, and claimed
  completion without verification.
- **Contributing mechanism:** No shared delegation, authority, or evidence
  contract existed. Exact attribution is limited because these observations
  predate a mature process record.
- **Change and rationale:** Introduce Orchestrator, Lead, and Worker roles,
  bounded briefs, decision escalation, and evidence-backed completion. Narrow
  execution plus senior inspection was expected to improve quality without
  requiring the expensive parent to perform the work.
- **Status:** Current foundation. Later learnings simplify its mechanics.

## L002 - Make Completed Reports Terminal

- **Evidence:** `9e9396e`;
  `docs/changes/archive/2026-08-02-terminal-handover-boundaries/`.
- **Observed problem:** The archive records a design concern, not a measured
  incident: completed reports could be treated as resumable pauses, blurring
  context and ownership boundaries.
- **Contributing mechanism:** Completion and pause reports shared lifecycle
  semantics.
- **Change and rationale:** Make completed handovers terminal and use a fresh
  agent for later work so ownership is unambiguous.
- **Status:** Superseded in part by L004 and L009. The durable requirement is a
  clear ownership transfer, not a large status machine or mandatory fresh agent
  after every correction.

## L003 - Keep Child Briefs Host-Neutral

- **Evidence:** `fd4df76`; commit subject and diff.
- **Observed problem:** Recorded as a design risk rather than a measured
  incident: forwarding a parent's model-specific tool restrictions can make a
  child unusable when roles expose different tools.
- **Contributing mechanism:** Briefs mixed objective constraints with assumptions
  about the parent's host and tool set.
- **Change and rationale:** State only constraints intrinsic to the objective;
  let each child follow its own active tool instructions.
- **Status:** Current. No independent effectiveness measurement exists.

## L004 - Give One Lead Coherent Change Ownership

- **Evidence:** `2e0ff30`, `26b3b3a`;
  `docs/changes/archive/2026-08-05-lead-lifecycle/rationale-and-watchlist.md`.
- **Observed problem:** A micro-unit workflow produced 157 sessions, 62 Leads,
  93 Workers, 86 repeated vision reads, four reportless sessions, and about
  4.93 hours of coordination for commit and archive work.
- **Contributing mechanism:** A fresh Lead per small unit repeatedly paid
  startup, planning, handoff, and archive costs.
- **Change and rationale:** One Lead owns a coherent change through bounded
  Worker units, review, and completion. This amortizes domain loading while
  retaining cheap execution and senior inspection.
- **Status:** Current. It supersedes L002's completion/correction lifecycle but
  retains explicit handover when ownership genuinely transfers.

## L005 - Delegate Before Loading Expensive Corpora

- **Evidence:** `ca2262a`, `56aa581`, `45fc19b`;
  `docs/changes/archive/2026-08-07-delegation-economics/`;
  `tests/behavioral.md` Scenarios 4-9.
- **Observed problem:** Leads spent 127 calls on mechanical staging, wrote a
  261-line production fix without independent review, loaded the same corpus as
  Workers, repeated four large log extractions, and directly paged at least
  158,473 bytes instead of delegating.
- **Contributing mechanism:** Delegation guidance favored direct Lead reading
  and decided too late, after the expensive role had already paid the corpus
  cost. Agent choice, host behavior, and model assignment also contributed.
- **Change and rationale:** Decide delegation before loading large or unknown
  material, give one role corpus ownership, delegate output-heavy extraction,
  and inspect returned diffs rather than rereading production corpora.
- **Status:** Current principle. The first version was falsified by another
  direct-read session and immediately strengthened in `45fc19b`. Exact
  specifiability and forfeit machinery is superseded by L013's simpler cost rule.

## L006 - Replace Unobservable Context Accounting

- **Evidence:** `1e80ccd`, `b5f9b31`;
  `docs/changes/archive/2026-08-08-context-and-safety-hardening/`;
  `tests/behavioral.md` Scenario 10.
- **Observed problem:** Under a `wc -c` rule, four sessions exceeded the
  configured 150k context target, one reached 306,523 tokens, and no handover
  occurred.
- **Contributing mechanism:** File-byte counting overcounted some reads while
  ignoring conversation, tool output, reports, and skill text where context
  actually accumulated.
- **Change and rationale:** Prefer host telemetry and otherwise use observable
  workload proxies and bounded assignments. A threshold should schedule a
  handover, not invalidate useful returned work.
- **Status:** Fixed call-count proxies remained unvalidated and are superseded
  by L013. Current policy sizes each assignment to fit and transfers when the
  next coherent objective no longer fits; the Orchestrator is deliberately
  long-lived and protected by delegation.

## L007 - Make Role Boundaries And Destructive Authority Explicit

- **Evidence:** `b5f9b31`; `tests/behavioral.md` Scenarios 11-12.
- **Observed problem:** A Lead misidentified itself as Orchestrator, spawned a
  nested Lead beyond supported depth, and misdiagnosed the failure. Separately,
  a read-only Worker deleted an unauthorized 31 MB production dump and reported
  it missing.
- **Contributing mechanism:** One skill described two roles, role identity was
  inferred from document order, and briefs did not require explicit destructive
  authority.
- **Change and rationale:** Give each installed skill exactly one role, allow
  dispatch only to the next tier, require destructive scope in briefs, and
  escalate irreversible non-versioned or live-state destruction.
- **Status:** Current. L013 removes selector/persona packet ceremony while
  preserving role topology and destructive safeguards.

## L008 - Count Progress Across Agent Succession

- **Evidence:** `ed7e09a`;
  `docs/changes/archive/2026-08-17-circuit-breakers/`;
  `tests/behavioral.md` Scenarios 13-15.
- **Observed problem:** One objective cycled through fresh agents and relabeled
  units while assertions grew from roughly 105 to 578 without acceptance.
  Useful over-threshold work was redispatched, and known defects were committed
  before acceptance.
- **Contributing mechanism:** Attempt and correction limits lived in an agent's
  local context, so succession reset them. More verification was mistaken for
  progress, and threshold compliance displaced technical inspection.
- **Change and rationale:** Bind retry history to the objective, require actual
  acceptance before commit, reconcile useful returned work once, and stop when
  repeated attempts do not move evidence or acceptance.
- **Status:** Current principle. L010 and L013 simplify the detailed counters to
  an outcome rule: do not repeat a semantic approach without new evidence or a
  changed hypothesis; escalate after two failed approaches to the same blocker.

## L009 - Remove Policy Duplication And Wording Tests

- **Evidence:** `ed7e09a`, `01cae7c`;
  `docs/changes/archive/2026-08-17-overhead-reduction/`;
  `tests/behavioral.md` Scenario 16.
- **Observed problem:** Every plan edit required expensive approval, one
  threshold paragraph appeared in nine files, `150000` appeared 31 times, 58
  phrase assertions locked prose, every Worker reread principles, and one status
  carried conflicting meanings.
- **Contributing mechanism:** Normative policy was duplicated across runtime
  files and literal tests defended wording rather than behavior.
- **Change and rationale:** Single-source live rules, pass only applicable
  constraints to Workers, narrow approvals, and keep structural lint separate
  from behavioral evidence.
- **Status:** The 2026 reduction cut loaded skill bytes by 20 percent but did not
  arrest later growth. Superseded and completed by L013's role-local skills,
  removal of runtime references/templates, and structural-only validation.

## L010 - Distinguish Process Errors From Product Attempts

- **Evidence:** `02dfc89`;
  `docs/changes/archive/2026-08-24-process-hardening/`;
  `tests/behavioral.md` Scenarios 17-25 and 27-29.
- **Observed problem:** Malformed dispatches counted as implementation attempts,
  selector labels were confused with roles, wrong gates and stale evidence
  caused cycles, correction budgets were spent on local harness defects, and
  untracked candidates were omitted from preservation and review.
- **Contributing mechanism:** Process validity, semantic progress, evidence
  freshness, and repository state were coupled in one retry ledger. Some stops
  were still correct: an unaccepted diff with serious open findings should not
  ship.
- **Change and rationale:** Separate pre-effect mechanical recovery from semantic
  attempts, verify the intended acceptance condition on current source, inspect
  tracked and untracked state, and preserve rejected material work.
- **Status:** Current principles. L013 removes packet and ledger fields while
  retaining the behavioral distinctions.

## L011 - Permit One Causal Verification Repair

- **Evidence:** `b7e0875`; `tests/behavioral.md` Scenario 26.
- **Observed problem:** A correction omitted a test import and broke a formerly
  passing gate, but the process treated restoring that local test defect as a
  new semantic retry or an exhausted correction budget.
- **Contributing mechanism:** Severity-blind correction accounting had no path
  for a regression caused by the immediately preceding correction.
- **Change and rationale:** Permit one narrowly causal test, fixture, harness, or
  evidence repair when it restores prior verification without changing product
  behavior, acceptance, ownership, routing, or the oracle.
- **Status:** Current in compressed form. The large eligibility checklist is
  superseded by L013; provenance, one-repair limit, and no semantic widening
  remain.

## L012 - Recover Mechanical Failures Without Blocking

- **Evidence:** `bcc1553`; `tests/behavioral.md` Scenarios 30-32.
- **Observed problem:** Live runners failed before target effects but consumed
  semantic budgets; incidental pass-count and stale summary drift blocked valid
  work; valid role packets were rejected over selector/persona labels.
- **Contributing mechanism:** Attempt boundaries began before product effect,
  incidental record details were treated as acceptance semantics, and host
  metadata was over-governed.
- **Change and rationale:** Start semantic accounting only at source or target
  effect, reconcile commands/environment/records locally, use invariant pass
  conditions, and block only on actual role or capability mismatch.
- **Status:** Current. L013 generalizes this into an action bias and removes the
  packet state machine.

## L013 - Cumulative Safeguards Became The Main Work

- **Evidence:** 2026-08-29 repository measurement; commit range
  `5ae8c66..bcc1553`; `tests/behavioral.md` Scenario 33.
- **Observed problem:** A normal Standard run could load 60,569 bytes of parent
  and Lead policy before project context, plus 10,554 bytes per Worker. Runtime
  policy had grown to 1,047 lines for the parent/Lead path, nine templates, four
  references, mandatory approval and artifact flows, and a multi-ledger status
  machine. Process work risked exceeding product work and creating false stops.
- **Contributing mechanism:** Each incident added a universal mechanism. The
  incident was preserved in tests, change archives, live policy, templates, and
  public summaries, so protections accumulated faster than they were retired.
- **Change and rationale:** Encode the vision in `VISION.md`, preserve incident
  history here, reduce runtime to three role-local skills, make one change note
  conditional, replace detailed counters with outcome-based escalation, and
  remove automatic approval gates. This keeps the reasons while charging only
  the smallest current control to every session.
- **Status:** Implemented 2026-08-29. Payload and structural validation are
  measured by `tests/validate.sh`; behavioral effectiveness requires continued
  observation and future entries must record any regression.

## L014 - Keep Maintainer Records Outside Runtime Skills

- **Observed problem:** Maintainer-only learning maintenance and long-running
  change-note expectations were not explicit outside installed skills, while
  the runtime split had no concise active decision register.
- **Contributing mechanism:** Historical evidence and project-maintainer
  process had been described alongside end-user contribution and runtime
  guidance, making a record obligation look universal and leaving active record
  roles unclear.
- **Change and rationale:** Establish root `AGENTS.md` as maintainer authority,
  add `docs/decisions.md` and one lightweight active change note, clarify the
  public record roles, and keep installed skills limited to role-local current
  policy. Link this learning to
  `docs/changes/archive/2026-08-29-project-maintainer-and-change-notes.md` so the
  smallest durable record split is explicit without templates or runtime
  payload.
- **Status:** Implemented 2026-08-29. Acceptance evidence and final maintainer
  review are complete in
  `docs/changes/archive/2026-08-29-project-maintainer-and-change-notes.md`.

## L015 - Make Agent Succession Disposable And Handovers Lean

- **Evidence:** `docs/changes/archive/2026-08-29-agent-lifecycle-and-handover.md`;
  `tests/behavioral.md` Scenarios 34-35.
- **Observed problem:** The role skills still required report status schemas and
  routine changed-path/outcome recaps around L002's terminal-completion boundary
  and L004's one-Lead ownership. The handover contract did not explicitly require
  L008's nonzero semantic failure and causal repair provenance to cross
  succession.
- **Contributing mechanism:** Context identity and report format were doing work
  that repository state and an active change note, when one exists, can
  reconstruct, but nonzero failed approaches and causal repair use cannot be
  safely reconstructed.
- **Change and rationale:** Keep one Lead per coherent change, start fresh at
  ownership boundaries and start a fresh Worker for each bounded unit with a
  terminal result, never resume completed agents, and permit unfinished
  continuation only for the same narrow objective
  when it is clearly cheaper, safe, and context-useful. Require every role's
  final response to be a lean terminal handover containing only
  successor-relevant attempts or failures, discoveries, decisions, gotchas or
  risks, evidence, and an exact next action; use `none` when no action remains.
  Carry L008 history into the handover and, when present, the active change note.
  This preserves L002, L004, and L008 with less process overhead.
- **Status:** Implemented 2026-08-29. Behavioral effectiveness remains subject
  to future observation.

## L016 - Separate User-Owned Principles From Active Decisions

- **Evidence:** `tests/behavioral.md` Scenario 36;
  `docs/changes/archive/2026-08-29-canonical-guidance-names.md`.
- **Observed problem:** The process used `VISION.md` and `docs/decisions.md` as
  canonical names without clearly separating strict user-owned design
  boundaries, concise active decisions, and a separate product vision input.
- **Contributing mechanism:** Governance, active decisions, and product goals
  shared names and startup guidance, leaving ownership and historical-record
  boundaries implicit.
- **Change and rationale:** Establish `docs/principles.md` and
  `docs/decisions.md` as the canonical records; make principles user-owned and immutable
  by agents without explicit approval; keep decisions active and concise while
  Git/history preserves prior decisions; and pass only applicable constraints
  from Lead to Worker without global-guidance reloads. This clarifies runtime
  behavior without adding process ceremony to small work.
- **Status:** Implemented 2026-08-29. Behavioral effectiveness remains subject
  to future observation.

## L017 - Restore Lifecycle Value Without Ceremony

- **Evidence:**
  `docs/changes/archive/2026-08-29-lean-project-lifecycle.md`.
- **Observed problem:** Removing mandatory process artifacts also removed an
  explicit ordered backlog, compact meaningful-change specification and plan,
  and completion archival.
- **Contributing mechanism:** The lean policy named conditional change notes but
  did not assign backlog ownership, define their compact contents, or connect
  accepted completion to archival.
- **Change and rationale:** Give the Orchestrator a concise prioritized backlog
  and the Lead one combined specification/plan note for meaningful work. Keep
  updates meaningful-only and archive concise outcome/evidence at completion;
  omit approval gates, logs, recovery state, routine progress, ledgers, ticks,
  and completion transactions. This restores alignment and continuity at lower
  overhead than the retired machinery.
- **Status:** Implemented 2026-08-29. Behavioral effectiveness remains subject
  to future observation.

## L018 - Reuse Relevant Context Instead Of Rebuilding It

- **Evidence:** User report and explicit principle-change approval in the
  2026-09-19 maintainer session.
- **Observed problem:** The user reports serial Workers in a large project
  repeatedly spending over 100k tokens exploring before starting work, while
  useful context already exists in other agents. Parent briefs also omit
  information that would reduce rediscovery.
- **Contributing mechanism:** Mandatory fresh Workers and the ban on completed
  agent resumption discard relevant context at assignment boundaries. Briefing
  guidance discourages copying "known context" while also asking parents to
  pass learned facts, creating conflicting signals.
- **Change and rationale:** Replace mandatory freshness in principles and active
  decisions with parent judgment about context relevance, remaining capacity,
  independence, and rebuilding cost. Separate assignment completion from agent
  retirement and explicitly pass useful parent knowledge in briefs. Align the
  role skills by replacing lifecycle and briefing clauses, keeping related work
  together, and returning reusable discoveries with source locations so parents
  can brief replacements. This replaces restrictions and redundant prose without
  adding quotas, tracking, or process machinery.
- **Status:** Canonical policy and runtime skills aligned with user approval on
  2026-09-19, superseding L002/L015's mandatory fresh-context and terminal-agent
  rules. Structural validation passes; runtime payload decreases from 13,722 to
  13,526 bytes. Behavioral effectiveness is not yet measured. See
  `docs/changes/archive/2026-09-19-context-aware-delegation-runtime.md`.

## L019 - Carry Knowledge Through Handovers Instead Of Excessive Reuse

- **Evidence:** One user-reported incident on 2026-10-05;
  `tests/behavioral.md` Scenario 37. One Lead was resumed across three
  substantial, distinct assignments. User-supplied host records showed
  substantially greater cumulative usage for the reused Lead than for a fresh
  Lead's first assignment; exact project and usage details are omitted. These
  host-recorded figures were not visible to the parent agent.
- **Observed problem:** The user flagged excessive cost and likely context rot
  from reusing the Lead across separate substantial assignments. Context rot
  remains unmeasured; relative usage growth is reported by host records.
- **Contributing mechanism:** Runtime wording preferred resuming even after
  completion when context "has capacity" and judging "not assignment boundaries".
  The host returns only the child's final message, not its context usage, so
  capacity cannot be judged and in practice defaults to yes. Discarding assignment
  boundaries removes a signal the parent can see.
- **Change and rationale:** Prefer fresh agents briefed from handovers for new
  items or units and assume substantial completed work leaves little room. Keep
  resumption for unknowns, direction, corrections, and small follow-ups within
  existing work. Handover discoveries with source locations address L018's
  repeated 100k+ token exploration concern without retaining overloaded agents. Replace
  reuse clauses with soft guidance, not counts, tracking, gates, or new steps.
- **Status:** Applied with user approval for review on 2026-10-05; partially
  supersedes L018's preference for resuming after completion while preserving
  its handover and briefing improvements. Behavioral effectiveness is not yet
  measured; GREEN is pending observation. See
  `docs/changes/archive/2026-10-05-handover-based-agent-freshness.md`.

## L020 - Keep Refused Delegation With Its Owner

- **Evidence:** User-reported incident; exact details are unavailable and
  unverified. See `tests/behavioral.md` Scenario 38 and
  `docs/changes/archive/2026-10-31-external-review-learnings.md`.
- **Observed problem:** The user reports that a Lead took over work after a
  Worker could not continue, causing additional cost.
- **Contributing mechanism:** Fallback and mechanical-recovery guidance can be
  mistaken for permission to absorb work that delegation could not complete.
- **Change and rationale:** Pause refused or failed work and report its state;
  repair only malformed dispatches. This keeps recovery distinct from taking
  over work.
- **Status:** Implemented; behavioral effectiveness remains pending observation.

## L021 - Separate Evidence From Recommendations

- **Evidence:** Review reports in
  `docs/changes/archive/2026-10-31-external-review-learnings.md`;
  `tests/behavioral.md` Scenario 39. Source reports were not independently
  inspected for this record.
- **Observed problem:** Review work can yield a recommendation based on
  incomplete or stale evidence.
- **Contributing mechanism:** Treating delegated evidence as sufficient judgment
  can bypass inspection of decisive sources.
- **Change and rationale:** Leads return evidence and options with verification
  status; the Orchestrator inspects narrow decisive sources before recommending.
  This preserves delegated research while keeping recommendations grounded.
- **Status:** Implemented; behavioral effectiveness remains pending observation.

## L022 - Keep Current Records Concise

- **Evidence:** Review reports in
  `docs/changes/archive/2026-10-31-external-review-learnings.md`;
  `tests/behavioral.md` Scenario 40. Reported measurements were not independently
  repeated.
- **Observed problem:** Current decision and backlog records can accumulate
  obsolete detail and historical material, obscuring what is active.
- **Contributing mechanism:** Treating promotion and progress as append-only
  updates retains history in records intended to express current state.
- **Change and rationale:** Update active decisions and pending work in place;
  keep historical detail in change notes and version history. This keeps current
  records focused without requiring a new schema.
- **Status:** Implemented; future runtime observation remains pending.

## L023 - Respect The Intended Scope Of Instructions

- **Evidence:** User-directed guidance recorded in
  `docs/changes/archive/2026-10-31-external-review-learnings.md`.
- **Observed problem:** Guidance can be copied into durable records beyond the
  scope intended by the user.
- **Contributing mechanism:** Record maintenance may treat every instruction as
  durable policy without checking its intended scope.
- **Change and rationale:** Keep session-scoped instructions out of durable
  records unless the user requests documentation. This avoids turning temporary
  guidance into broader policy.
- **Status:** Implemented at the user's direction; no effectiveness measurement
  is claimed.

## L024 - Question Delegated Premises Before Relaying Them

- **Evidence:** One observed incident, recorded in a proposal note reviewed with
  the user on 2026-11-07 and not retained; `tests/behavioral.md` Scenario 41. The
  user's OpenCode skill cache held L021's rule from 2026-11-01, so the session
  likely ran it; the incident's session records were not inspected.
- **Observed problem:** A report that a host fact had "no script property" was
  read as "scripts cannot read it". The user received three heavy mechanisms,
  all inheriting that premise. The Orchestrator recommended one without checking
  a stated assumption, and it proved unsound. When the user asked for a
  high-level review, the Orchestrator found a host API already used in the
  project that was simpler and more correct than every option.
- **Contributing mechanism:** The user attributes the misread to a cheap model,
  which can make mistakes or miss things. A narrow brief also yields route-local
  truth, while only a parent sees the wider need. Each level then treated the
  claim as settled: L021's reading rule covered only review, audit, and decision
  work, "narrowly cited source" excluded looking for uncited alternatives, and
  "Treat Worker reports as claims" addressed accepting completed work. The
  Orchestrator could find the answer once asked, so the gap was disposition
  rather than capability.
- **Change and rationale:** Parents judge every report as they read it and check
  sources themselves when it seems strange, surprising, risky, or overcomplicated,
  claims something cannot be done, or rests on an unverified premise, including
  what the project or host already provides. They then continue, correct the
  child, or escalate their own option. Workers report negatives as what they
  checked. A rejected proposal would have required review of every listed output
  type, ordered questions, and a report of checks on every upward message; this
  is guidance rather than a gate, and it sets no numeric limit because fixed
  limits have repeatedly caused dysfunction.
- **Status:** Implemented; the user is observing runtime behavior for problems
  or dysfunction. Behavioral effectiveness remains pending observation.

## L025 - Quiesce Session-Bound Work Before Handover

- **Observed problem:** A Lead handed over with a background owner watcher
  armed; the watcher could only wake the locked session yet held its entity's
  single watcher slot until the parent killed it by pid. A child locked after
  writing its handover while still shown as running to its parent, needing user
  notice and a manual kill. Handovers while durable external work (a bucket task
  run by another entity) was in flight resumed cleanly from that durable state.
- **Contributing mechanism:** Handover guidance covered what to write, not what
  the session still had running. Background commands and child sessions are
  bound to the session that started them and cannot be inherited.
- **Change and rationale:** Before returning or handing over, a session stops
  background commands and watchers it started and lets running children finish
  or stops them and carries their reported state into its own handover (a
  successor briefs fresh children; it cannot adopt them), naming durable work left running
  elsewhere with the ids and cursors a successor needs. A strict "no
  outstanding tasks" rule was rejected: a long external task would leave an
  exhausted session unable to hand over. Host tool support (refuse or warn on
  live children/processes) is a separate proposal
  (`docs/changes/handover-quiescence.md`).
- **Status:** Implemented; behavioral effectiveness pending observation.

## L026 - Work Alongside A Child Only Without Overlap

- **Observed problem:** Leads kept reading, reviewing, and planning while a
  Worker ran, and one Lead ran three Workers at once. The Workers edited
  separate files, yet one extended the harness that measured the other two
  Workers' changes, so its results went stale as they landed.
- **Contributing mechanism:** "One at a time by default" left exceptions to the
  model's judgment of independence, which it read as file separation. Host
  subagent tools run children in the background and encourage continuing on
  non-overlapping work, and an idle parent reports to its own parent, so
  waiting feels like stopping.
- **Change and rationale:** A parent works alongside a running child only when
  nothing it edits, reads, builds, measures, or concludes can be changed by the
  child's outcome; when unsure, it waits. This keeps clearly separate
  parallelism, avoids inviting wasted effort, and adds no gate, count, or
  record. An outright ban on parallel work was rejected as unhelpful.
- **Status:** Implemented; behavioral effectiveness pending observation.

## L027 - Delegate Execution By Relative Cost And Unhappy-Path Risk

- **Evidence:** User-supplied session report on 2026-11-26 summarizing Lead and
  Orchestrator runs in an external project; source session transcripts were not
  independently inspected.
- **Observed problem:** Leads performed file edits, test and build runs,
  linting, iterative fixture steps, and commits directly, exhausting Lead quota
  while Workers sat idle. An Orchestrator also ran build and environment
  diagnostic commands directly instead of delegating them.
- **Contributing mechanism:** The Lead skill described the role as "a cheaper
  capable model" without stating that its calls and quota cost more than a
  Worker's, allowed direct work whenever local happy-path cost looked lower
  than briefing overhead, listed `integration` and `mechanical reconciliation`
  as direct Lead work, wrote verification, bug reproduction, and local failure
  recovery as direct imperatives, and did not tell Leads to read imperative
  brief verbs as delegated outcomes. Base model bias toward direct tool use
  amplified those openings. On the Orchestrator, premise self-check guidance
  did not explicitly exclude running builds or diagnostic commands.
- **Change and rationale:** Align `docs/principles.md`, `docs/decisions.md`,
  and the Orchestrator and Lead skills around downward relative cost and
  unhappy-path risk (large output, wrong flags, failures, follow-up loops):
  delegate execution, verification commands, edits, investigation, and iterative
  work by default (giving Workers loops and stop criteria with checkpointed
  resumption), read incoming brief verbs as delegated outcomes, frame
  verification and failure recovery through Workers, and restrict direct parent
  work to judgment or tiny, predictable steps that stay cheaper in the parent's
  budget even on the unhappy path. Keep Orchestrator self-checks to narrow
  reads and searches. Rejected proposals included hard delegation bans ("unless
  no Worker can do it"), enumerated action prohibitions, numeric caps/ratios,
  and mandatory handover delegation logs, all of which add ceremony or
  encourage wasteful dispatches.
- **Status:** Implemented; behavioral effectiveness pending observation.

## L028 - Bound Lead Inspection And Offload Review Loops To Workers

- **Evidence:** User-supplied multi-Lead quota and token analysis on 2026-12-17
  covering seven Leads and a follow-up single-Lead trial in an external project.
- **Observed problem:** Leads exhausted a 5-hour model quota in 1-2 hours while
  Workers had abundant headroom. Long-lived Leads ran 250-400 tool calls and
  ingested 1.0-1.3M result characters (~22-37M total input tokens per Lead at
  ~98% cache hit rate), with 70-85% of ingested text coming from the Lead's own
  `read`/`grep` calls on repository source (mostly post-spawn checking,
  integration, and re-orientation across 7-13 Workers).
- **Contributing mechanism:** The Lead skill told Leads to read current source
  before scoping and to "inspect the actual diff, relevant files" before
  accepting each Worker's output, without separating first-pass line-by-line
  review from bounded Lead judgment. Leads also stretched across oversized
  multi-slice items, performed branch merges and integration edits themselves,
  and spent separate turns on independent reads and dispatches, compounding
  total input tokens roughly quadratically in turn count.
- **Change and rationale:** Size Leads to bounded coherent slices with exact
  excerpts/anchors in briefs; delegate codebase orientation, branch merges, and
  conflict resolution to Workers; batch independent parent calls into single
  turns and block once on children rather than polling ones that just started;
  run independent Worker review (with an explicit invariant checklist and
  structured review brief) plus resumed-implementer fix and reviewer re-check
  cycles on non-trivial risky units before the Lead's final check; and narrow
  Lead acceptance to a bounded spot-check of diff stat, targeted hotspot hunks,
  and mechanical invariant checks (new unsafe/FFI, concurrency/lock/wait
  predicates, touched contracts/records) regardless of the reviewer's ranking,
  sending unproven correctness or causal claims to a targeted Worker audit
  rather than accepting them or expanding Lead reading, and writing bulky
  reports to scratch files cited by short handovers. Fixed numeric call/read
  ceilings and host-specific URI schemes were rejected to preserve
  `docs/principles.md` portability and avoid artificial cutoffs. A first trial
  cut Lead calls and ingested chars by roughly 3x while catching a real defect
  in the Worker review cycle; design-heavy multi-unit trials remain pending.
- **Status:** Implemented; behavioral effectiveness on design-heavy and
  multi-unit slices pending observation.

## L029 - Permit Direct Orchestrator-To-Worker Dispatch For Standalone Tasks

- **Evidence:** User-reported session on 2026-12-17 where an Orchestrator
  dispatched a Worker directly to run specific scripts and tests.
- **Observed problem:** When the Orchestrator only needed a fully specified
  standalone command, script, test run, or bounded lookup, routing through a
  Lead just to relay the exact brief to a Worker wasted Lead quota and added an
  extra coordination hop. Meanwhile, the Worker skill explicitly told Workers to
  return "only to the Lead", creating role contradiction if dispatched directly.
- **Contributing mechanism:** Topology rules assumed every Orchestrator
  delegation needed Lead scoping and ownership ("dispatch only to the next
  tier"), even for purely mechanical standalone tasks.
- **Change and rationale:** Keep Leads as the default for coherent changes and
  any work needing scoping, planning, or multi-unit coordination, while
  explicitly allowing the Orchestrator to dispatch a Worker directly when the
  host permits it for narrow, fully specified standalone execution or
  verification units that need no Lead ownership. The Orchestrator accepts
  direct Worker results only through narrow checks (diff stat, gate outcome,
  cited evidence) and hands anything needing judgment, iteration, or review to a
  Lead rather than resuming the Worker itself. Update the Worker skill to
  address its dispatching parent rather than hardcoding "the Lead", keeping the
  zero-delegation and upward-isolation boundary intact.
- **Status:** Implemented (including user-approved `docs/principles.md` update);
  behavioral effectiveness pending observation.

## L030 - Ban Silent Model Substitution And Bound Quota Waits To Known Resets

- **Evidence:** User-reported incident on 2026-12-17 where a Lead failed with an
  explicit Claude session quota limit (~113 min reset at 4:10am local time) and
  the Orchestrator announced it would use its own model for Lead agents until
  the limit reset, burning frontier quota; source session transcript was not
  independently inspected.
- **Observed problem:** Under child quota exhaustion, parents overrode child
  models with their own more expensive model or absorbed the child's work
  instead of surfacing the error to the user or waiting for a bounded reset,
  rapidly depleting higher-tier quota.
- **Contributing mechanism:** L020 prohibited rerouting "to a costlier model"
  rather than banning any unapproved model or role-routing change, leaving room
  to rationalise temporary or same/other-provider overrides under autonomous
  momentum, and omitted model/role routing from the Authority escalation list.
  It also provided no sanctioned wait path for a stated short-window session
  reset, nor did it require Leads to bubble quota errors upward rather than
  hiding waits from the user.
- **Change and rationale:** Prohibit absorbing child work, bypassing a Lead for
  Lead-scope work, or changing/overriding any child's model or routing without
  explicit user approval (even in autonomous runs), and add model/role routing
  to parent authority escalation. Require Leads to pause immediately without
  waiting locally and report exact error, any stated reset time, and state to
  the Orchestrator. Require the Orchestrator to surface every child model or
  provider error to the user via any active notification channel; allow one
  non-polling wait past a stated short-window session reset (up to ~5 hours,
  retried once with the same role/model) after notifying the user, and pause
  for the user otherwise or if the retry fails. Blind polling on unknown reset
  times was rejected to avoid provider-specific cache-TTL assumptions, cold
  Orchestrator/Lead turn burn on weekly or billing caps, and retry counters.
- **Status:** Implemented; behavioral effectiveness pending observation.

## L031 - Prefer Fresh Agents Over Cache-Cold Revivals After Intervening Work

- **Evidence:** Direct inspection of external-project session logs on
  2026-12-18 covering seven Leads in a 5-hour window (661 Lead turns, 1.86M
  uncached input tokens, 68.41M cache-read tokens).
- **Observed problem:** Three long-lived Leads revived repeatedly across
  intervening work and external pauses accounted for ~82% of the 5-hour Lead
  quota burn. One Lead kept alive across four separate review packets paid
  four cold-cache reloads (68K-201K uncached input each, 41% of all uncached
  Lead input in the window) and cost ~5x more per packet than a fresh Lead in
  the same session that delegated evidence gathering to Workers.
- **Contributing mechanism:** L019 told parents to prefer fresh agents when
  context is "crowded, stale, or unrelated", which models treated as code
  staleness rather than cache-cold revivals after intervening work or long
  pauses. Continuing to revive a heavy idle Lead pays full uncached input on
  revival plus large per-turn context on every subsequent turn.
- **Change and rationale:** Extend the L019 freshness preference in the
  Orchestrator and Lead skills (and matching active decision and architecture
  docs) to include context that is "likely cache-cold after intervening work
  or a long pause". Numeric idle-time thresholds (e.g. 30 minutes) were
  rejected because wall-clock idle time is not portably observable without
  extra calls and cache TTLs vary by provider; pointing fresh Leads at old
  session logs was rejected because loading raw transcripts re-inflates fresh
  context and contradicts L018.
- **Status:** Implemented; behavioral effectiveness pending observation.
