---
name: continuous-learning
description: Automatically extract reusable patterns, workarounds, and debugging techniques from sessions and save them as learned skills or directives for future use.
version: 1.0
priority: HIGH
---

# Continuous Learning Skill

Extract reusable patterns, workarounds, and lessons learned from coding sessions into persistent project knowledge.

## When to Use

- After solving a tricky bug or compilation error
- When discovering non-obvious framework or library quirks
- When formulating a repeatable workflow pattern
- When user provides recurring preferences or corrections

## Pattern Types to Detect

| Pattern | Description | Action |
|---------|-------------|--------|
| `error_resolution` | How specific errors were resolved | Document error string, cause, and minimal fix |
| `user_corrections` | User preference or correction | Add to project rules or directives |
| `workarounds` | Solutions to library quirks or API bugs | Document workaround snippet and reason |
| `debugging_techniques` | Systematic inspection approaches that worked | Document sequence of commands and diagnostic checks |

## Pattern Format

When capturing a learning:

```markdown
# [Descriptive Pattern Name]

**Context:** [When this applies]

### Problem
[Exact error or problem encountered]

### Solution / Workaround
[Deterministic code or fix]

### When to Apply
[Triggers or symptoms that indicate this pattern]
```
