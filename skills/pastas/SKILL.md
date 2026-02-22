---
name: pastas
description: Copy-paste prompt snippets for steering Claude through research, planning, implementation, refactoring, and testing phases.
argument-hint: category
user-invokable: true
disable-model-invocation: true
---

# Pastas

The user wants a ready-made prompt snippet to copy from your response.

**Behavior:**

- If `$ARGUMENTS` matches a category below, show only that category's pastas.
- If `$ARGUMENTS` is empty, show ALL categories and ALL pastas in one go.
- If `$ARGUMENTS` is a freeform topic (not a category name), generate 3-4 new pastas for that topic in the same terse, directive style as the examples below. One line, imperative, no fluff.

**Formatting rules:**

- Present each pasta as a single inline code span so it can be copied.
- Number them within each category.
- Use category headers (### Category Name) to separate sections.
- After displaying, stop. Do not ask follow-up questions. Do not prompt for selection. The user will copy what they need directly from the output.

---

## Categories and Pastas

### research

1. `Read this entire folder deeply. Every file, every function, every type. Understand the intricacies — implicit contracts, ordering dependencies, silent fallbacks, magic values. Write your findings to RESEARCH.md. Do not propose solutions. Observation only.`
2. `You missed something. Go back and re-read. Trace the full call chain from entry point to exit. Map every side effect. Update RESEARCH.md.`
3. `Now read the tests. What is tested? What is not? What assumptions do the tests encode? Add a section to RESEARCH.md.`
4. `Read the config files, the CI pipeline, the build scripts. Understand how this project is built, deployed, and run. Add a section to RESEARCH.md.`

### planning

1. `Write the implementation plan to PLAN.md. Include the approach, every file to be changed, actual code snippets (not pseudocode), type signatures, and what will be tested. Do not implement anything.`
2. `I've added NOTEs to PLAN.md. Read each one carefully and address every single one in the next revision. Do not skip any. Do not implement yet.`
3. `Are you sure this is correct? Re-read the relevant source files and verify every assumption in the plan against the actual code. Check for things you might have overlooked. Do not implement yet.`
4. `Think about edge cases. What happens when the input is empty? Null? Malformed? What happens under concurrent access? What happens if the dependency is unavailable? Update the plan.`
5. `Simplify. This is over-engineered. Remove unnecessary abstractions, extra layers, and anything not strictly required. Update PLAN.md.`
6. `This plan touches too many files. Reduce the scope. What is the minimal set of changes needed? Update PLAN.md.`

### implement

1. `The plan is approved. Implement it all. When done with a task, mark it completed in PLAN.md. Do not stop until finished. Do not add unnecessary comments. Continuously run typecheck.`
2. `Proceed to implementation. Follow the plan exactly. If something is ambiguous, stop and ask. Do not guess.`
3. `Don't add anything I didn't ask for. No extra helpers, no utility functions, no "while we're at it" improvements. Only what's in the plan.`
4. `Stop adding things. You've introduced code that isn't in the plan. Remove it and get back on track.`

### refactor

1. `Refactor this module. Do not change any public API or external behavior. Internal restructuring only. Run all existing tests after each change to confirm nothing breaks.`
2. `This code has too many responsibilities. Split it into smaller, focused modules. Each module should do one thing. Preserve all existing behavior.`
3. `Remove dead code. Find every unused function, type, import, and variable in this scope. Delete them. Do not comment them out. Run typecheck after.`
4. `Extract the duplicated logic into a shared function. Find every place it appears, replace with the shared version, and verify behavior is identical.`

### testing

1. `Write tests for the module I just pointed to. Cover the happy path, edge cases, error paths, and boundary conditions. Use the existing test patterns in this codebase. Do not modify source code.`
2. `The tests are passing but they're shallow. Add cases for null input, empty collections, concurrent access, timeouts, and malformed data. Use the existing test framework.`
3. `Run the full test suite. For every failure, explain the root cause and fix it. Do not skip or disable failing tests.`
4. `Add integration tests that cover the full flow from entry point to response. Mock only external dependencies. Use realistic data.`

### review

1. `Review this diff for correctness, security issues, and unintended behavior changes. Flag anything suspicious. Do not suggest style changes.`
2. `Read the PR description, then read every changed file. Does the code match the stated intent? Are there missing edge cases? Summarize findings.`
3. `Check for regressions. What existing behavior could this change break? Trace every caller of the modified functions. List risks.`

### debug

1. `Something is wrong. Read the error, trace it back to the root cause, and explain what is happening and why before proposing a fix.`
2. `Add logging at every decision point in this flow. Log inputs, outputs, and branch conditions. Do not change any logic. I need to see what's happening.`
3. `This fix is a band-aid. Find the actual root cause. Why does this state occur in the first place? Fix that instead.`
4. `Check git log and git diff for recent changes in this area. Correlate the timing of the bug with the change history. Find the commit that introduced it.`

### corrections

1. `Stop. Re-read the plan. You've deviated from what was approved. Revert the last change and follow the plan as written.`
2. `This is wrong. Stop and explain what you did and why, then wait for my correction.`
3. `Revert this. Go back to the state before this change. Wait for new direction.`
4. `Are you sure about this? Double check the types, the error paths, and the return values. Run the typecheck and fix anything that breaks.`

### general

1. `Read carefully and think about the intricacies. What are you missing? What implicit assumptions are you making? What could go wrong?`
2. `Are you sure it's correct? Trace through the logic step by step. Verify against the actual codebase, not your assumptions.`
3. `You're going too fast. Slow down. Re-read the relevant files and make sure you understand the full picture before continuing.`
4. `Re-read RESEARCH.md and PLAN.md. Context may have been lost. Resume from where you left off.`
5. `Summarize what you've done so far and what remains. Reference the checklist in PLAN.md.`

---

## Generating New Pastas

If the user asks for a pasta on a topic not listed above, generate one following these rules:
- One line, no line breaks.
- Imperative tone. Direct. No hedging.
- Specific actions, not vague instructions.
- End with a constraint or guardrail where appropriate ("do not X", "only Y").
- Present it as an inline code span.
