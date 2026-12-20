# skill/

*Status: not started. Scripts built in Phase 2, the skill in Phase 3 of the [roadmap](../docs/roadmap.md).*

The scanner itself, packaged as an agent skill: the instructions an AI agent follows to apply the [rubric](../rubric/) to a [capture](../capture/) and return findings with evidence.

**Will hold:**

| Path | What it is |
|---|---|
| `SKILL.md` | The instructions the agent follows |
| `references/` | The rubric and worked examples the agent consults |
| `scripts/` | The observable checks: deterministic scripts with no AI, so the same capture always gives the same result |

**Produces:** findings in the [finding format](../docs/how-it-works.md#what-a-finding-looks-like), and a readable report in six areas.

`SKILL.md` is added only when the skill actually works, so no agent loads an unfinished one.
