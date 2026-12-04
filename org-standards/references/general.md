# General rules

For every change, whatever its language.

### GEN-SCOPE-001 · Stay within the plan · HIGH

**Rule.** A change does what its plan asks, and nothing beyond it.
**Why.** Unrelated changes hide in a review of something else, and the approver signs off on what they didn't ask for.
**Breaks it.** Renaming or reformatting unrelated files, upgrading dependencies the plan didn't mention, refactoring code the feature doesn't need.
**Instead.** Leave unrelated code as it is. Suggest the other change in the summary.

### GEN-TEST-001 · New behaviour has tests · HIGH

**Rule.** Behaviour a change adds or changes is covered by an automated test that would fail without it.
**Why.** Untested behaviour breaks silently on the next change.
**Breaks it.** A new endpoint, service method, component or branch of logic with no test exercising it.
**Instead.** Add a test at the lowest level that shows the behaviour: a unit test for logic, a slice or component test for a web layer.

### GEN-TEST-002 · Tests assert outcomes · MEDIUM

**Rule.** A test asserts what the code produces, not only that it runs.
**Why.** A test without a meaningful assertion passes whatever the code does.
**Breaks it.** A test that calls the code and asserts nothing, only `isNotNull()`, or only that a mock was called.
**Instead.** Assert the returned value, the response body and status, or the state the code changed.

### GEN-CODE-001 · No leftover debugging · MEDIUM

**Rule.** No debugging output or temporary code in a change.
**Why.** It leaks into logs and consoles, and hides real output.
**Breaks it.** `System.out.println`, `printStackTrace()`, `console.log`, `debugger`, disabled tests, hard-coded test data in production code.
**Instead.** Remove it, or use the logger at the right level.

### GEN-CODE-002 · No dead code · LOW

**Rule.** A change leaves no commented-out code, unused methods, unused imports or unreachable branches.
**Why.** Dead code is read, maintained and misunderstood like live code.
**Instead.** Delete it. Version control keeps the history.

### GEN-CODE-003 · No anonymous TODOs · LOW

**Rule.** A `TODO` or `FIXME` names the issue that tracks it.
**Why.** An untracked TODO is never done.
**Instead.** `// TODO(#123): ...`, or do it now, or drop it.
