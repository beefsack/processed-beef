# Active Decisions

This register contains only active durable decisions for the lean runtime and
record split. It is not a template or a ceremony.

- Installed skills contain current role-local runtime policy only. Project
  records, templates, and historical payloads are not installed skill runtime.
- Repository rules (`AGENTS.md`, `docs/principles.md`) override conflicting
  process defaults in the skills; explicit user intent and safety outrank both.
- Skills are distributed from the Agent Skills `skills/` layout via `npx skills`,
  `gh skill`, or copying, and to OpenCode via `skills.urls` pointing at
  `skills/index.json` on `main`. There is no OpenCode plugin: cached plugin
  specs never refresh. Index versions are content-derived and gated by
  `tests/validate.sh`.
- `docs/principles.md` contains strict project-wide design boundaries owned by
  the user; `docs/decisions.md` is the active decision register; `docs/changes/` is
  active change state;
  `docs/changes/archive/` is archived change history.
- `docs/learnings.md` remains separate maintainer-only historical evidence.
  Its maintenance is governed by root `AGENTS.md`, not by installed skills.
- Recommendations to the user belong to the Orchestrator. For review, audit,
  or decision work, Leads supply evidence and options rather than verdicts.
  Leads mark review or decision evidence verified/unverified and recommend only
  when asked.
- Child reports are claims, including blockers, findings, and proposals. A
  parent judges each report as it reads it. A strange, surprising, risky, or
  overcomplicated result, a claim that something cannot be done, or an
  unverified premise prompts the parent's own narrow check of the sources and
  of what the project or host already provides, before acting or relaying. The
  parent then continues, corrects the child, or escalates its own option; the
  Orchestrator asks a pointed question when a check outgrows a narrow look.
  This is judgment, with no fixed limit, count, or gate.
- Instructions the user scopes to a session, whether labelled as controls or
  not, stay in that session, not project documentation or commits, unless the
  user explicitly asks to document them.
- The Orchestrator owns concise prioritized `docs/backlog.md`. It contains one line
  per pending or active meaningful change, with a link and priority or
  dependency context; lines state pending work only, are rewritten as work
  advances, and are removed when done. History lives in change notes and Git;
  trivial requests need no line.
- The Lead owns one active `docs/changes/<slug>.md` for a meaningful change. It
  combines goal, scope and non-goals, acceptance, approach, bounded units and
  dependencies, and verification. It changes only for meaningful intent,
  material decision, plan, blocker, accepted-evidence, or outcome changes.
  Workers never maintain project records.
- Completion verifies acceptance, promotes authorized durable decisions, adds
  concise outcome and evidence, archives the one note, and removes its completed
  backlog line. No approval gate, log, state or recovery file, routine progress
  record, retry ledger, tick, or completion transaction is required.
- `docs/decisions.md` contains concise active decisions only, not append-only history.
  Agents may maintain it as authorized decisions become active, change, or are
  superseded by editing the relevant entry in place, not as dated or
  evidence-bearing additions; material decisions remain user-owned, and
  Git/history preserves prior decisions.
- Retain one Lead through a coherent slice; resume agents for unknowns,
  direction, corrections, and small follow-ups within their work. Prefer fresh
  agents briefed from handovers for new slices, items, or units, independent
  review, or context that is crowded, stale, unrelated, or likely cache-cold
  after intervening work or a long pause. Assume substantial completed work
  leaves little capacity; handovers carry knowledge between items. No fixed
  counts.
- Orchestrator-to-Lead and parent-to-Worker briefs pass relevant knowledge
  already available to the parent: learned facts, exact excerpts, decisions,
  source locations, and useful evidence alongside the objective and constraints.
  For resumed agents, focus on the next objective and intervening changes. Avoid
  policy dumps, whole-document reloads, and transcripts, not useful starting
  context; do not make children rediscover what the parent already knows.
- The Orchestrator defaults to a Lead for coherent changes or work needing
  scoping, planning, or multi-unit coordination, but may dispatch a Worker
  directly when the host permits it for narrow, fully specified standalone
  execution or verification units (such as running a specific script, test
  suite, or bounded lookup) that need no Lead scoping or change ownership.
  Accept a direct Worker's result by narrow checks (diff stat, gate outcome,
  cited evidence); if it needs judgment, iteration, or review, hand it to a Lead
  rather than resuming the Worker directly. Workers always return only to their
  dispatching parent and never delegate or contact higher tiers or the user.
- Refused or failed delegation (quota, rate limit, auth, permission, model
  refusal) is not mechanical: fix only a malformed dispatch; never absorb the
  child's work, bypass a Lead for Lead-scope work, or change/override any
  child's model or routing without explicit user approval, even in autonomous
  runs. Leads never wait locally for quota; they pause immediately and report
  the exact error, any stated reset time, and exact state to the Orchestrator.
  The Orchestrator always surfaces every child model or provider error (direct
  or bubbled up) to the user via any active notification channel. Only when a
  quota or rate-limit error states a concrete reset time within a short session
  window (up to ~5 hours, not a daily/weekly/billing cap or unknown duration)
  and the host supports a single non-polling wait (native timer/schedule or
  non-timing-out wait; never polling across turns), the Orchestrator notifies
  the user of the error, state, and planned resume time first, waits once past
  the reset, and retries the same role/model once (resuming a paused Lead for a
  Worker limit); otherwise, or if that retry fails, it leaves the work paused
  for the user. Unavailable nesting/capability retains the shallowest-safe
  fallback, with escalation only for material quality, cost, or risk
  differences.
- Final results are lean handovers; completed agents remain available for small
  follow-ups. Include only continuation- or successor-relevant attempts or
  failures, discoveries with
  source locations, decisions, gotchas or risks, evidence, and an exact next
  action; use `none` when no action remains. Do not require routine
  changed-path/outcome recaps, transcripts, repeated briefs, schemas,
  lifecycle/status machines, fixed token/tool ceilings, counters, or ledgers.
- Parent tiers protect their scarcer budget and context by delegating execution,
  verification commands, edits, branch merges and conflict resolution,
  orientation and investigation, and iterative or open-ended work downward by
  default, reading imperative verbs in incoming briefs as outcomes to deliver
  through children, batching independent reads and dispatches when safe, and
  blocking once on a child rather than polling one that just started. Act
  directly only for parent judgment or tiny, predictable steps that stay cheaper
  in the parent's own budget even on the unhappy path (large output, failures,
  or follow-up debugging). Lead acceptance uses a bounded spot-check (diff stat,
  targeted hotspot hunks, and mechanical invariant checks for unsafe/FFI,
  concurrency/wait predicates, and touched contracts or records, regardless of
  the reviewer's ranking) rather than whole-file browsing or line-by-line
  review; a bounded spot-check never substitutes for proof, so unproven
  correctness or causal claims go to a targeted Worker audit instead of being
  accepted or expanding Lead reading. Non-trivial risky units run an independent
  Worker review-brief and implementer-fix cycle before the Lead's final
  spot-check, and bulky evidence or review briefs go in scratch files cited by a
  short handover. Orchestrator premise self-checks stay narrow reads and
  searches; builds, command runs, and environment diagnosis go downward. No
  delegation ratios, tool caps, or routine handover delegation logs apply.
