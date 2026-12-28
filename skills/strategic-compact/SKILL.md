---
name: strategic-compact
description: Context window management and strategic compaction principles to preserve context through task phases and prevent memory degradation.
version: 1.0
priority: MEDIUM
---

# Strategic Context Management & Compaction

Provides principles for preserving context efficiency and avoiding token bloat across long agent sessions.

## Core Principles

1. **Compact at Logical Boundaries**:
   - After exploration, before execution (summarize research, clear raw grep/file dumps).
   - After milestone completion (clear intermediate debug logs, maintain updated state).
   - Before major context switches.

2. **Keep Working Memory Lean**:
   - Don't view whole multi-thousand line files when only a function is needed.
   - Use targeted grep and slice ranges.
   - Avoid re-printing large outputs when summaries suffice.

3. **Deterministic Persistence**:
   - Push large data and artifacts into `.tmp/` or markdown summaries rather than raw prompt context.
   - Use structured task tracking files (e.g. `{task-slug}.md`).
