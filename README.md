# AI Skills: Golden Thumb, Max Efficiency & Game Development Coordinator

Reusable agent skills for software development, research, creative production and everyday multi-step work.

**Recommended: use both together.** Golden Thumb defines what a good, verified result looks like; Max Efficiency helps reach that result without unnecessary tool calls, repeated work, or coordination overhead.

| Skill | Purpose |
| --- | --- |
| [Golden Thumb](golden-thumb/SKILL.md) | Define completion, inspect the real state, execute, verify actual behaviour, and hand over cleanly. |
| [Max Efficiency](max-efficiency/SKILL.md) | Reuse evidence, batch compatible tasks, reduce overhead, and preserve essential checks. |
| [Game Development Coordinator](game-development-coordinator/SKILL.md) | Dot-to-Astra coordination for graphical/game-development projects, verified batches and selective fresh-chat handovers. |

## Install in Codex

Download or clone this repository. Inspect the skill instructions and references before installing. Copy the skill folders you want (including all their subfolders) into one of these locations:

- Windows (all projects): `%USERPROFILE%\.agents\skills\`
- macOS/Linux (all projects): `~/.agents/skills/`
- One repository only: `.agents/skills/` at the repository root.

These are the locations in the [current Codex skills documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills). Some existing installations already discover the legacy `.codex/skills/` directory; if both skills are visible there, leave them in place. Use one location, not duplicate copies. Do not overwrite customised versions without reviewing them.

Open Codex and confirm the installed skills appear in the skill picker. Restart Codex if necessary.

## Use both in one prompt

```text
$golden-thumb $max-efficiency

Implement the requested change in my existing project.
Verify the actual user workflow, fix any regressions, and report
the result and remaining limitations.
```

You can also invoke either skill individually. Use the amount of planning and verification appropriate to the task; quick questions do not need a full engineering process.

## Coordinate a game-development project

Use [Game Development Coordinator](game-development-coordinator/README.md) as a Dot coordinating an Astra/Codex builder for graphical and game-development projects. Keep Golden Thumb and Max Efficiency on the builder side where appropriate. The [evaluation](game-development-coordinator/evaluation/README.md) includes synthetic fixtures and observed results, with limitations; it does not promise a fixed usage saving.

## Design principles

- Evidence of completion matters more than a polished status report.
- Keep safety, permissions, correctness and independent checks intact.
- Reuse current evidence and prefer useful parallel work over repeated polling.
- Stop when the requested work and its checks are complete, not when a budget is exhausted.

These are instruction-based skills, not executables, model upgrades or guarantees of measured usage savings. They require no scripts, dependencies or credentials of their own.

## Feedback

If you try these skills, I'd love to hear what worked and what didn't. Please [share your feedback in GitHub Issues](https://github.com/Decco-ox/AI-Skills/issues/new). Include the model, task, which skill(s) you used, and how the result compared with your usual workflow. Measured time, token usage or verification results are especially helpful, but informal feedback is welcome too. Please omit private prompts, credentials and project data.
