---
name: verify
description: Run comprehensive quality gate verification across build, typecheck, lint, test, and security.
---

# /verify - Quality Gate Verification

$ARGUMENTS

---
## Purpose
Execute a comprehensive 5-phase verification on the current codebase state.

---
## Workflow Steps

1. **Build Check**: Ensure compilation succeeds.
2. **Type Check**: TypeScript / Python type consistency check.
3. **Lint Check**: Linting rules and code formatting.
4. **Test Suite**: Run full test coverage.
5. **Hygiene & Security**: Check for leaked secrets or stray console logs.

---
## Report Summary Format
```markdown
VERIFICATION: [PASS/FAIL]

Build:    [OK/FAIL]
Types:    [OK/X errors]
Lint:     [OK/X issues]
Tests:    [X/Y passed, Z% coverage]
Secrets:  [OK/X found]
```
