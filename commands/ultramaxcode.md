---
description: "Trigger for the ultramaxcode skill — max-effort posture + standing multi-agent Workflow orchestration. The skill carries the substance; this command just invokes it."
---

Activate **ultramaxcode** mode for this session.

Invoke the `ultramaxcode` skill via the Skill tool and follow it exactly — it is the single
source of truth for the posture (effort handling, the standing Workflow opt-in, the
solo-vs-workflow boundary, and the deactivation rules).

If `$ARGUMENTS` is non-empty, treat it as the first task to run under the posture; otherwise
activate the posture and await the next request.

$ARGUMENTS
