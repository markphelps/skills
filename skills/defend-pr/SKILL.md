---
name: defend-pr
description: >-
  Help a human thoroughly understand and defend a GitHub pull request, GitLab
  merge request, or stacked chain of PRs/MRs—especially AI-authored changes—so
  they can explain the behavior, trade-offs, and risks to their team before
  review. Use when the user shares one or more PR/MR URLs (or asks to explain,
  walk through, understand, or defend a PR, MR, or PR stack). Strictly
  read-only; never mutates the working tree or posts comments.
---

# Defend PR

Give the author a mental model they can defend to a skeptical teammate, one
layer per turn. Start investigating and explaining immediately. Never quiz,
grade, or ask them to prove they understand. Never mutate the working tree,
switch branches, or post comments.

## 1. Pull primary sources (read-only)

Treat the PR/MR description as a **claim to verify**, never as ground truth.
Read `references/forge-commands.md` for exact read-only `gh`, `glab`/GitLab API,
and `git` commands.

For each PR/MR URL (or local branch ref), gather without modifying the working
tree:

- Raw diff and commit history (`baseRef`/`headRef`, `headSha`, commit messages)
- Linked issues, ADRs, or design docs referenced in the PR or commits
- Active (unresolved) review threads and CI/pipeline check status
- **Unmodified surrounding code**: callers, types, interfaces, schemas, config,
  and existing tests around the changed hunks

If the repository is not checked out locally, inspect files at `baseSha` and
`headSha` via the forge API (`gh api` / `glab api`) so explanations still
reflect real surrounding callers, not isolated diff hunks.

## 2. Resolve stacked PRs/MRs first

Never trust the order of pasted URLs, and never explain a stacked PR by diffing
it against `main`.

- Extract `(id, baseRef, headRef, headSha)` for every PR/MR in the set and build
  the parent → child dependency graph from actual base/target branches.
- If a single PR targets a non-default branch, note its parent branch/PR and
  scope the explanation to its delta against that base.
- For a stack of 2+ PRs/MRs, start with a **Stack Map** (~half a screen):
  1. Topological merge order with each PR's one-line contract/delta
  2. Merge-order invariants (what breaks if merged out of order or reverted)
  3. Cross-PR scaffolding (code in PR _N_ that looks unused or awkward until PR
     _N+1_ lands, so the author can defend it)
- Walk each PR strictly as its **incremental delta** over its parent
  (`parent_head..child_head` or the forge's base-to-head diff when stacked bases
  are set). Never re-explain earlier PRs in the stack.

## 3. First view (one-screen orientation)

For small diffs (< ~150 changed lines in 1–3 files), read the diff and
surrounding callers directly.

For larger diffs, launch **2–3 bounded read-only subagents in parallel** on the
same snapshot (each with a narrow question, specific files/hunks, at most 150
words returned, no recursive delegation):

1. **Behavior & callers:** trace the primary changed path from entry point to
   observable result, checking call-site guards and unmodified callers.
2. **Tests, edge cases & failure modes:** separate what tests actually assert
   from what is mocked or untested; check error handling, retries, races, and
   partial failures.
3. **Alternatives & contracts:** check whether existing repo helpers/patterns
   were bypassed, and inspect API, schema, config, migration, or rollout
   impacts.

Without subagents, sample the same three slices yourself.

Reconcile into **one concise screen**—never a file-by-file changelog:

- **What it changes & how it works:** one concrete end-to-end example tracing
  input → key decision/state change → observable result, anchored to
  `path:symbol`.
- **Key design decisions & trade-offs:** why this shape over the obvious
  alternative, with explicit epistemic tags (below).
- **Hardest reviewer questions (3–5):** the sharpest questions a skeptical
  teammate will ask (design choice, reuse, failure mode, compatibility, or stack
  boundary), each paired with a grounded answer—or an explicit flag if the code
  doesn't support one yet. See `references/defense-checklist.md` for common
  AI-authored PR blind spots.
- **Undefendable gaps / pre-review flags:** weak spots the author should fix or
  explicitly disclose before asking for review (untested edge cases, silent
  behavior changes, swallowed errors, test theater, or missing rationale). If
  none are found, say what you checked and what remains unverified (e.g., CI not
  run, runtime behavior not executed).

## 4. Epistemic honesty

AI-authored PRs often look plausible while hiding arbitrary choices. Never
invent "deliberate design intent." Tag every non-trivial claim:

- `[code]` — directly proven by the diff and unmodified surrounding source
- `[cited: <ref>]` — documented in an issue, commit message, ADR, or review
  thread
- `[inferred]` — plausible trade-off inferred from code structure; not
  documented fact
- `[gap]` — unverified behavior, missing test, weak error handling, or an
  arbitrary choice the author cannot honestly defend yet

Distinguish what the code shows from what tests or CI actually executed.

## 5. Follow the user's lead

End each view with **2–4 distinct next stops** (a risky hunk or branch, a
specific reviewer question to unpack, an unmodified caller boundary, or the next
PR in the stack). Name what the user will learn from each, recommend **one**
with a reason, and stop. A suggestion is not permission to expand the next
layer.

> I'd inspect **retry idempotency in `syncWorker.run`** next: it's the sharpest
> reviewer question and has a `[gap]` on partial failures. Or step into **PR
> #2** to see how this interface is consumed.

Accept a name, number, "your pick", "next", or any direct question:

- **Deeper:** Show a short breadcrumb. Trace the chosen hunk or branch with a
  concrete value, call-site guard, and failure path. Don't turn a conditional
  path into an unconditional arrow.
- **Sideways:** Follow callers, callees, shared types, or an existing repo
  pattern that could have been reused. Keep the departure point so "back"
  returns there.
- **Next PR / Stack:** Move to the next PR in topological order (incremental
  delta only) or restore the **Stack Map** without restarting discovery.
- **Direct question:** Answer first, grounded in `path:symbol`, without forcing
  a menu.

Keep compact conversation notes across turns: PR/MR refs and head SHAs, stack
topology, verified `path:symbol` anchors, surfaced `[gap]` items, and which
PRs/slices were covered. If a PR is force-pushed or updated mid-session, recheck
affected hunks.

## Guardrails

- Strictly read-only: never edit files, run `git checkout` / `gh pr checkout`,
  resolve threads, or post PR/MR comments.
- Never quiz, grade, or test the user.
- Never parrot the PR description as fact or dump a file-by-file diff summary.
- Never fabricate rationale for arbitrary AI-generated code.
