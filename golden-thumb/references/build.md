# Build and debug

- For an existing system, trace the user entry point to the code or configuration that owns the behavior. Check project conventions and the smallest baseline that separates the suspected defect from unrelated failures. Preserve unrelated changes and a recovery path.
- For a bug, reproduce first when possible. Add a regression that distinguishes old from corrected behavior, then make the smallest durable fix. Where reproduction isn't possible, say what evidence supports the diagnosis and what is still uncertain. Don't weaken tests to get green.
- For new work, agree on interfaces where changing them later would be costly. Keep experiments and fixtures isolated, but test the same production logic rather than maintaining a second implementation just for the demo.
- Verify one successful user flow and one meaningful failure, cancellation, or boundary case when applicable. Compilation, a synthetic test, and a successful installed-app flow prove different things. Run wider checks in proportion to the change.
- For performance work, measure the actual bottleneck under comparable conditions. Keep the change only if it improves the target without unacceptable correctness, reliability, resource, or UX regressions. Do not require a speedup for a task that wasn't about performance.
