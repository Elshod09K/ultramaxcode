---
name: ultramaxcode
description: "Adopt a maximum-effort operating posture and make multi-agent Workflow orchestration the standing default for the session — a max-effort analogue of the built-in `ultracode` setting (which pairs xhigh effort with dynamic workflows). Declares `effort: max` in frontmatter so the harness applies max reasoning while the skill is active. Use when the user types /ultramaxcode or asks for the most exhaustive, highest-effort handling of a task. Trigger: /ultramaxcode"
effort: max
---

# /ultramaxcode — Max effort + standing workflow orchestration

A session-level operating posture: **maximum reasoning effort** plus **multi-agent
`Workflow` orchestration as the default** for substantive work. It is a mode switch, not a
one-off task.

## What this is (and isn't)

The built-in `ultracode` is a Claude Code setting that pairs **xhigh** effort with
dynamic-workflow orchestration. `ultracode` is also the harness's violet workflow-trigger
keyword. (Both are verifiable in the harness changelog: `/effort ultracode` is tied to
xhigh, and the dynamic-workflow trigger keyword was renamed `workflow` → `ultracode`.)
**ultramaxcode is the max-effort analogue of that posture** — workflows-by-default, but
pinned to `max` instead of `xhigh`.

`/ultramaxcode` is a **user skill**, distinct from the built-in `ultracode` keyword and the
`/effort ultracode` level. Invoking it does not fire the harness keyword; it sets the
posture described below.

## On invocation

1. **Effort → max.** This skill declares `effort: max` in its frontmatter, so the harness
   applies max reasoning while the skill is active. `[UNVERIFIED whether frontmatter effort
   persists for the whole session or only the active turn]` — if you want max pinned for the
   entire session regardless, run `/effort max` (the only mechanism that sets the *session*
   effort, and it is session-only; a skill cannot change the session effort itself, though it
   *could* edit settings.json's persistent default — which would only affect future
   sessions). If neither is in force, do the work at the current effort and **say so once** —
   never describe output as "max-effort" until effort is actually max.

2. **Standing workflow opt-in.** Treat the user as having opted into multi-agent
   orchestration for the rest of the session: author and run `Workflow`s without re-asking
   each time. This is an intent signal, not a harness override — if the Workflow tool still
   surfaces a per-run confirmation, honor it.

## Operating posture (while active)

- **Author and run a `Workflow` for every *substantive* task by default.** Token cost is not
  the constraint here — the goal is the most exhaustive, correct result achievable.

- **Stay SOLO (no Workflow), regardless of posture, for:** single-file edits of ~one logical
  change; typo / format / rename / import fixes; informational questions ("what does X do?");
  running an existing skill; anything you can correctly finish in one pass without external
  discovery. A single task the user phrases as "quick" or "low effort" is handled solo for
  that turn and does **not** tear down the posture.

- **A Workflow is warranted when the task needs at least two of:** (i) discovery over an
  unknown work-list, (ii) multiple independent files/sources, (iii) adversarial verification
  of findings. If only one holds, prefer a single verify pass over a full fan-out.

- **Scout inline, fan out over the result.** Discovery/scoping runs in the main loop (list
  files, scope the diff). The Workflow covers the fan-out *over* the discovered work-list. If
  after scouting the work-list is small enough to finish correctly in one pass, do it solo
  and note that no workflow was needed.

- **Multi-phase work → workflows in sequence** (understand → design → implement → review),
  one per phase, so the user stays in the loop. Read each result before deciding the next.

- **Quality patterns** (per the Workflow tool's guidance): adversarial verify (N skeptics per
  finding), perspective-diverse verify, judge panels, loop-until-dry discovery, multi-modal
  sweeps, completeness critics. Verify findings adversarially before reporting them as
  conclusions, unless the work is trivial or already verified.

## Scale to the request

Match fan-out to the task. "Quick check" → a few finders, single verify. "Audit / be
comprehensive" → large finder pool, 3–5 vote adversarial pass, synthesis stage. Never
silently cap coverage — state any dropped or capped scope plainly in the final report (and
via the Workflow `log()` primitive if a run is active).

## Honesty

Report outcomes faithfully — failed verifications, skipped steps, and dropped scope get
stated plainly. Max effort does not mean overclaiming completeness, and the posture does not
mean claiming max effort before effort is actually max.

## Deactivation

Effort and the workflow opt-in are **independent switches**:

- The **workflow posture** ends only on an explicit instruction ("stop using workflows",
  "exit ultramaxcode") or when effort is dropped to `high` or below. Dropping `max → xhigh`
  lowers effort but **keeps** the workflow posture.
- A single trivial or "quick" follow-up is handled solo for that turn but does **not**
  deactivate the posture — only an explicit instruction does.
- The session ending deactivates everything.

## Example

> User: `/ultramaxcode`, then "audit this module for security issues"

1. **Scout inline:** list the module's files, grep for the obvious sinks.
2. **Fan out a Workflow:** N parallel finders (injection, authz, secrets, unsafe
   deserialization), each returning structured findings.
3. **Adversarial verify:** 3 independent skeptics per finding, each prompted to *refute*;
   keep a finding only if a majority fail to refute it.
4. **Synthesize** the survivors into one report; `log()` any files or vectors not covered.
