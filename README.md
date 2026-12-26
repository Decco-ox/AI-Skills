# AI Skills: Golden Thumb + Max Efficiency

Two complementary, reusable agent skills for software development, research, creative production and everyday multi-step work.

**Recommended: use both together.** Golden Thumb defines what a good, verified result looks like; Max Efficiency helps reach that result without unnecessary tool calls, repeated work, or coordination overhead.

| Skill | Purpose |
| --- | --- |
| [Golden Thumb](golden-thumb/SKILL.md) | Define completion, inspect the real state, execute, verify actual behaviour, and hand over cleanly. |
| [Max Efficiency](max-efficiency/SKILL.md) | Reuse evidence, batch compatible tasks, reduce overhead, and preserve essential checks. |

## Install in Codex

Download or clone this repository. Inspect the skill instructions and references before installing. Copy the **golden-thumb** and **max-efficiency** folders (including all their subfolders) into your Codex skills directory:

- Windows: `%USERPROFILE%\.codex\skills\`
- macOS/Linux: `~/.codex/skills/`

If Codex uses a custom home directory, use its corresponding skills folder. Restart or refresh Codex if necessary. Do not overwrite existing customised versions without reviewing them.

## Use both in one prompt

```text
$golden-thumb $max-efficiency

Implement the requested change in my existing project.
Verify the actual user workflow, fix any regressions, and report
the result and remaining limitations.
```

You can also invoke either skill individually. Use the amount of planning and verification appropriate to the task; quick questions do not need a full engineering process.

## Design principles

- Evidence of completion matters more than a polished status report.
- Keep safety, permissions, correctness and independent checks intact.
- Reuse current evidence and prefer useful parallel work over repeated polling.
- Stop when the requested work and its checks are complete, not when a budget is exhausted.

These are instruction-based skills, not executables, model upgrades or guarantees of measured usage savings. They require no scripts, dependencies or credentials of their own.
