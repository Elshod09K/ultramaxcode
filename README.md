# ultramaxcode

A [Claude Code](https://claude.com/claude-code) **skill + slash command** that puts the
assistant into a maximum-effort operating posture with multi-agent **Workflow**
orchestration as the standing default.

Think of it as a **max-effort analogue of the built-in `ultracode` setting**: where
`ultracode` pairs `xhigh` reasoning effort with dynamic workflows, `ultramaxcode` pins effort
to `max` and makes "author and run a Workflow for every substantive task" the default for the
rest of the session.

> **Heads up:** `ultramaxcode` can spawn many parallel sub-agents per task and consume a large
> number of tokens. That is the point — it trades cost for the most exhaustive, correct result.
> Use it for hard, high-stakes work; it stays solo for trivial edits and questions.

## What it does

When you type `/ultramaxcode`:

1. **Effort → max.** The skill declares `effort: max` in its frontmatter, so the harness
   applies maximum reasoning while the skill is active.
2. **Standing workflow opt-in.** For the rest of the session, substantive tasks are handled
   by fanning out a `Workflow` (parallel finders → adversarial verification → synthesis)
   instead of a single pass — while trivial edits, renames, and informational questions stay
   solo so you don't pay for "workflow theater."

It scales fan-out to the request: a quick check uses a few agents; "audit this thoroughly"
uses a large finder pool with multi-vote adversarial verification and a synthesis stage.

## Install

Copy the two artifacts into your Claude Code config directory (`~/.claude`):

```bash
git clone https://github.com/Elshod09K/ultramaxcode.git
cd ultramaxcode
cp -r skills/ultramaxcode ~/.claude/skills/
cp commands/ultramaxcode.md ~/.claude/commands/
```

Restart Claude Code (or start a new session) so it picks up the new skill and command.

## Usage

```text
/ultramaxcode
```

…then give it a real task, or pass the task inline:

```text
/ultramaxcode audit the auth module for security issues
```

For effort to be pinned across the **entire** session (not just while the skill is active),
also run:

```text
/effort max
```

To exit the posture: say **"stop using workflows"** / **"exit ultramaxcode"**, or drop effort
to `high` or below.

## Files

| Path | Role |
|------|------|
| `skills/ultramaxcode/SKILL.md` | The substance — the full operating posture, the solo-vs-workflow boundary, and deactivation rules. Carries `effort: max`. |
| `commands/ultramaxcode.md` | A thin `/ultramaxcode` trigger that invokes the skill and passes through `$ARGUMENTS`. |

## Notes & caveats

- `/ultramaxcode` is a **user skill**, distinct from the built-in `ultracode` effort level and
  the `ultracode` dynamic-workflow trigger keyword. Invoking it does not fire the harness
  keyword; it sets the posture.
- Whether `effort:` frontmatter persists for the whole session or only the active turn is
  **unverified** against the harness internals — pair with `/effort max` if you want it pinned.
- Requires a Claude Code build new enough to support `effort:` skill frontmatter and the
  `Workflow` tool (dynamic workflows). On older builds the posture still works via plain
  English; the `effort: max` frontmatter may simply be ignored.

## License

MIT — see [`LICENSE`](LICENSE).
