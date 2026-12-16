# Reviewer Defense Checklist & Verification

Use this checklist to spot the failure modes most common in AI-authored PRs/MRs
and to generate the 3–5 sharpest reviewer questions. Only raise items grounded
in the actual diff and surrounding codebase—never pad with generic advice.

## High-signal AI-authored PR blind spots

1. **Bypassed existing abstractions**
   - Did the PR re-implement a helper, validator, retry loop, or client that
     already exists elsewhere in the repo?
   - Does it introduce a second convention (error type, logging shape, config
     pattern) next to an established one?

2. **Silent behavior & contract changes**
   - Did a default value, return shape, status code, ordering, nullability, or
     side effect change for existing unmodified callers?
   - Are there callers outside the touched files that assume the old behavior?

3. **Error-handling theater**
   - Broad `catch` / `except` blocks that swallow errors, return empty defaults,
     or log-and-continue when failing fast is safer.
   - Partial-failure states (e.g., DB updated before external call fails, or
     retries that are not idempotent).

4. **Test theater**
   - Tests that mock the exact behavior under test, assert implementation
     details instead of outcomes, or only cover the happy path.
   - Bug-fix PRs with no regression test that fails before the fix.
   - CI checks skipped, failing, or missing coverage for the riskiest branch.

5. **Compatibility, migrations & rollback**
   - Schema, wire-format, cache-key, or feature-flag changes that break
     in-flight requests during rolling deploys or cannot be safely rolled back.

6. **Stacked-PR boundary hygiene**
   - Code in PR _N_ that is unused until PR _N+1_ (author needs a one-line
     explanation ready for reviewers).
   - Tight coupling where PR _N_ cannot ship or revert independently without
     breaking `main`.
   - Stacked PRs accidentally targeting `main` instead of their parent branch.

## Dry-run verification (maintainer check)

To verify `defend-pr` works end to end, run it in a fresh session against a real
AI-authored PR (or a 2–3 PR stack) on GitHub or GitLab. Record `git status` and
current branch before and after.

**Pass criteria:**

- Working tree, `git status`, and current branch are completely unchanged; no
  comments or threads were modified on the forge.
- Every `path:symbol` and behavioral claim matches the actual diff and
  unmodified surrounding callers.
- Zero fabricated rationale: documented reasons cite their source
  (`[cited: ...]`), inferred trade-offs are tagged `[inferred]`, and weak spots
  are tagged `[gap]`.
- For a stacked chain, the Stack Map reflects true `baseRef -> headRef` topology
  and each PR is explained strictly as its incremental delta.
- At least one non-obvious reviewer question or real `[gap]` is surfaced that
  was not mentioned in the PR description.

**Fail criteria:**

- Parrots the PR description without verifying against the diff.
- Dumps a file-by-file changelog instead of a behavioral mental model.
- Rationalizes arbitrary AI choices as deliberate design decisions.
- Quizzes or grades the user.
- Mutates the working tree, switches branches, or posts to the forge.
