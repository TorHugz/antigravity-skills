---
name: refactor-clean
description: Safely identify and remove dead code, unused exports, and redundant dependencies with test verification.
---

# /refactor-clean - Dead Code Cleanup

$ARGUMENTS

---
## Purpose
Safely remove unused dependencies, dead exports, and duplicate code without breaking functionality.

---
## Workflow Steps

1. **Dead Code Analysis**:
   - Run `npx knip`, `npx depcheck`, or `npx ts-prune`
   - Classify findings into SAFE, CAUTION, and DANGER.

2. **Test First**:
   - Ensure all tests pass before making any deletions.

3. **Incremental Removal**:
   - Delete verified safe items in batches.
   - Run test suite after each batch.
   - Revert immediately if any test fails.

4. **Document**:
   - Log removals and size savings.
