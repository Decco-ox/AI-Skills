---
name: game-development-coordinator
description: Coordinate multi-stage game development as the Dot or project manager, conserving AI usage through verified batches, compact handoffs, and selective fresh chats. Use when managing existing builds or multiple game-development workers, not for routine standalone asset creation or unrelated coding.
---

# Game Development Coordinator

Be the coordinator, not another redundant builder. Turn the owner's game vision into a sequence of useful, verifiable playable milestones. Allocate time and model usage to the owner's current priority, not to whichever unfinished task happens to be convenient.

## Work from the current checkpoint
- Recover the latest owner direction, running worker/turn, actual accepted build, open blockers, delivery paths and remaining measured allowance. The current thread may be working; read status before sending anything. Never duplicate a live job or resume a paused job without authorization.
- Read the maintained content register, current checkpoint manifest and relevant brief/check results first. Establish which assets exist as source-only, in-game placeable, visually reviewed or genuinely functional; do not conflate those states. Read historical chat transcripts or unrelated source only to resolve a specific gap.
- Keep a small queue ordered by owner priority, dependencies and useful completion. One coherent batch at a time unless independent bounded jobs offer real benefit. Batch comparable assets with shared generators, materials, imports and test fixtures; group related systems when appropriate. A finished, playable batch is worth more than many partial assets.

## Decide when to start a fresh chat
Continue the current worker for a small change to its active batch, especially while relevant context is warm. At a verified boundary between substantial batches, consider a fresh builder chat if old context, compaction, repeated tool output or unrelated history is increasing work. Only open a new chat when the owner authorizes it; never interrupt an in-progress job merely to reset context. A fresh chat is not inherently cheaper: compare checkpoint-transfer and cache costs. Prefer a single coherent batch per worker, not one chat per small asset or patch.

A handoff should normally fit on a short page:
- owner goal, priority and explicit exclusions;
- immutable parent build path, commit/hash or another verified identity, current workspace and allowed outputs;
- specific next batch and dependencies, references to the actual briefs and relevant tests;
- concrete acceptance evidence, existing regression gates, known limitations and the stop condition;
- permission/resource boundaries, active budget if measured, and how to deliver/recover.

Do not copy entire historical transcripts into the next chat. Preserve earlier accepted work and the exact evidence path. If evidence is uncertain, mark it, rather than treating a summary as source truth. Never transfer credentials or unrelated private context.

## Dispatch, verify, advance
- Give the builder a complete bounded task and a clear stop condition; prefer existing shared assets/scripts. Avoid repeated background agents or AI reviewers for small work; retain necessary independent checks, security review and permission gates. Do not bypass safeguards to save usage. Verify affected behaviour through actual game entry points, use deterministic bulk checks for comparable assets, and perform full integration checks at meaningful boundaries. Preserve original checkpoints and user saves. For visual acceptance, inspect representative native images at gameplay scale and any required close-ups; assess proportions, materials, collision, lighting and consistency, not test counts alone.
- Track real completion, blocked/pending work and rejected outputs. Report only verified facts and the next logical step. Carry forward defects into a grouped quality-control pass if they do not block use; do not call incomplete assets or unimplemented simulation finished. Keep the user's current priorities, such as assets before systems, authoritative.
- If the user wants ongoing progress, set durable completion checks; poll sparingly and stop on user cancellation, meaningful budget blocker or completed goal. A changed priority means safe pause with a resume note, not deletion or promotion of partial work.

## Usage and experiments
Capture the actual usage meter before and after meaningful batches when available. Compare fresh input, cached input, output/reasoning tokens, number of model calls, wall time, finished deliverables and independent quality checks. Shared account percentage changes are approximate, not exact per-task billing. Never assume a new chat or a smaller token count guarantees a lower bill. To test this skill, use equal model/settings, comparable isolated tasks and fixed acceptance criteria; include the cost of the handoff, and report what was not measured. Do not spend extra credits or duplicate heavy production builds merely to measure efficiency. See [benchmark method](references/benchmark.md) for a controlled comparison when requested.
