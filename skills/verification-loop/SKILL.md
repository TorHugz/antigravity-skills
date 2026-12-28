---
name: verification-loop
description: Comprehensive multi-phase verification loop covering build, typecheck, lint, test, and security gates.
version: 1.0
priority: HIGH
---

# Verification Loop Skill

Systematic 5-phase quality gate verification before completing tasks or preparing pull requests.

## When to Use
- After finishing a feature or substantial code refactoring
- Before deployment or submitting code
- When ensuring no regressions were introduced

## Verification Phases

### Phase 1: Build Verification
Ensure the project compiles/builds without fatal errors:
- Node.js: `npm run build` or `pnpm build`
- Python: check imports, syntax `python -m py_compile ...`

### Phase 2: Type Check
Verify strict type consistency:
- TypeScript: `npx tsc --noEmit`
- Python: `mypy` or `pyright`

### Phase 3: Lint Check
Check code formatting and static analysis rules:
- JS/TS: `npm run lint` or `npx eslint .`
- Python: `flake8` or `ruff check .`

### Phase 4: Test Suite
Run unit and integration tests:
- JS/TS: `npm test` or `npx vitest run`
- Python: `pytest`

### Phase 5: Security & Hygiene Scan
- Check for leaked API keys, tokens, hardcoded secrets
- Check for leftover debug statements (`console.log`, `debugger`, `breakpoint()`)
