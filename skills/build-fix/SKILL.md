---
name: build-fix
description: Incrementally fix build and TypeScript errors with minimal diffs. Activates build-error-resolver agent.
---

# /build-fix - Incremental Build Error Resolution

$ARGUMENTS

---
## Purpose
Incrementally identify and resolve compilation, TypeScript, and bundler errors with smallest possible diffs.

---
## Workflow Steps

1. **Run Build / Typecheck**:
   - `npm run build` or `npx tsc --noEmit`
   - Capture errors and group by file.

2. **Fix Strategy**:
   - Fix one error at a time.
   - Use `build-error-resolver` principles: minimal diffs, no refactoring or redesign.
   - Re-test after each fix.

3. **Verify**:
   - Confirm build passes cleanly with exit code 0.
