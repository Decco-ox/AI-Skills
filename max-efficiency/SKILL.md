---
name: max-efficiency
description: Reduce AI usage, tool calls, and coordination overhead in multi-step or repetitive work. Use when the user asks to conserve usage, streamline execution, or get more verified work from a limited budget.
---

# Max Efficiency

Choose the least costly reliable way to deliver the requested result. Count likely rework, user effort, and verification as part of the cost. Preserve scope, quality, permissions, safety, and recovery requirements. When paired with Golden Thumb, use its existing plan and checks.

Select only the strategies that help. A simple request may need only a direct answer.

- **Reuse context.** Start from trusted results already available. Retrieve the relevant passage, change, or error. After an interruption, confirm what changed and resume from the last verified point.
- **Batch compatible work.** Group related reads or independent lookups. Reuse a tool, script, or test harness for repeated operations when it saves effort. Keep approval boundaries and individual failures visible.
- **Keep large outputs local.** Use deterministic tools for extraction, comparison, calculations, and validation. Return counts, differences, or exceptions with enough detail to investigate. Inspect more when the summary could hide a problem.
- **Spend reasoning where it changes decisions.** Handle routine steps directly. Investigate uncertainty, repeated failures, and consequential choices more deeply. Prefer one agent unless permitted parallel work or independent review adds clear value.
- **Verify incrementally.** Reuse evidence when the relevant inputs, environment, and success criteria still match. Check the affected behavior after a change. Broaden coverage for shared dependencies, integration, or higher risk. Preserve required independent and security checks.
- **Avoid idle calls.** Prefer completion signals or sensible waits. Before retrying, check whether the previous attempt took effect and what would make a retry succeed.
- **Keep handoffs short.** Share material results, blockers, and unverified gaps. Reuse existing records. Respect user-defined limits and stop requests. Report remaining allowance only from a reliable meter. Finish when the agreed result is verified.
