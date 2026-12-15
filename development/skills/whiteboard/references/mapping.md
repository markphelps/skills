# Saved architecture maps

Only for explicit writes. Reuse verified tour findings at the same revision. A
full map inventories all major areas; a topic map covers just that slice. For
`docs`, read `references/docs.md` before doing anything else.

## Contents

- Hard rules and storage
- External evidence and rationale
- Map phase: scouting, delegation, full and topic maps
- Friction and scout notes
- Refresh and docs write-back

## Hard rules

- **Leave source untouched.** Write only map artifacts, local scout notes and
  the local Git exclusion below. Record cleanup ideas instead of editing code.
  Only `/whiteboard docs` may change source, in a separate worktree and a
  checked comments-only commit (see `references/docs.md`).
- **Keep map artifacts local if desired.** Map files, supporting evidence under
  the map root, and `.map/` may be untracked or gitignored. They are local
  working state, not a requirement to change the repository's tracked files.
- **Persist external receipts.** Any citation or evidence outside the map
  artifacts—source code, existing docs, records, configuration, or similar
  repository files—must point to a persistent path committed in `HEAD`. Never
  cite an untracked, ignored, staged-only, or locally modified external file. If
  an external change matters, ask the user to commit it first and then map the
  new commit.
- **Never invent rationale.** Every claim about why something is the way it is
  carries an evidence tag. If there is no evidence, say so and log it as an open
  question.

## Where the map lives

- **Map artifacts:** `docs/map/`. Before creating it, check for an existing
  architecture or design-docs convention (`docs/architecture/`, `docs/design/`,
  `ARCHITECTURE.md`, `architecture/`). If one exists, ask the user once whether
  to put the map there instead, and record the choice in `.map/scout.md`.
  Overview files, region files, and supporting evidence under this root may be
  untracked or gitignored.
- **Local only:** `.map/` at the repo root, holding `scout.md`. On first run,
  add `/.map/` if missing to the local exclude file resolved by
  `git rev-parse --git-path info/exclude`, not `.gitignore`, so nothing personal
  or tool-specific touches the repo's tracked files. This matters most on repos
  the user doesn't own.

## External evidence boundary

Before scouting, run `git status --short`, resolve the source snapshot with
`git rev-parse --verify HEAD`, and check external receipts with
`git ls-tree -r --name-only HEAD`. The map root and `.map/` are explicit local
artifacts and are exempt from this check. For every receipt outside those
artifacts, read the committed version from `HEAD` (use `git show HEAD:<path>`
when the working tree may differ) and do not use pending edits as evidence. If
an external file is not present in `HEAD`, ask the user to commit it before
citing it. Record the full `HEAD` SHA in map frontmatter so the external
references can be checked later.

File templates are in `references/templates.md`. Read it before writing any map
file. Skill-maintainer fixture checks are documented in `references/testing.md`.

## Evidence tiers

Tag every claim about rationale (why, not what) with one of these, inline:

| Tag                         | Meaning                                                     |
| --------------------------- | ----------------------------------------------------------- |
| `[documented: <link/path>]` | An ADR, design doc, README, or PR/issue description says so |
| `[historical: <sha>]`       | A commit message or clear pattern of changes shows it       |
| `[inferred]`                | Your reading of the code; plausible but unconfirmed         |
| `[stated: <date>]`          | The user explained it in conversation and confirmed saving  |

Descriptions of _what_ the code does need a file receipt (`path/to/file.go`,
optionally a symbol) but no tier. Prefer the strongest tier available, and when
sources disagree (the ADR says one thing, the code does another), record both
and log the mismatch as friction.

## Map phase

### Scouting order

For a topic, scope all work to its boundary and immediate neighbors. For
`refresh`, start at the Refresh section below.

Scout cheaply before reading implementation code. Most architecture is visible
from the edges of a repo, and reading function bodies first fills the context
with detail before the shape is known. Work through these in order, stopping
early on small repos:

1. **Prior state:** existing `docs/map/`, `.map/scout.md` (known evidence
   sources, dead ends, leads from last time).
2. **Manifests and build:** `go.mod`, `package.json`, `Cargo.toml`,
   `pyproject.toml`, `Package.swift`, Dockerfiles, Makefiles, CI config,
   workspace/monorepo config. These reveal languages, major dependencies,
   deployables, and module boundaries.
3. **Entry points:** `main` packages, `cmd/`, server bootstraps, CLI roots, app
   delegates, exported library surfaces.
4. **Directory tree:** two or three levels deep, excluding vendored and
   generated code.
5. **Prose:** README, CONTRIBUTING, AGENTS.md/CLAUDE.md, `docs/`, and any
   records directory (`docs/records/`, `docs/adr/`, `docs/decisions/`, `adr/`).
6. **Git signals:**
   - hot files:
     `git log --since="1 year ago" --name-only --format= | sort | uniq -c | sort -rn | head -30`
   - big structural commits:
     `git log --date=short --format='%h %ad %s' --shortstat | grep -B2 -E '[0-9]{2,} files? changed'`
     (large refactors, moves, and rewrites often mark a decision)
   - when a component appeared:
     `git log --diff-filter=A --format='%h %ad %s' -- <path> | tail -1`
   - where a decision came from: `git log -S '<identifier>' --format='%h %s'`
7. **PR and issue history (if `gh` is available):** search merged PRs and issues
   for design discussion on the components found so far. Note useful labels or
   search terms in `scout.md` for next time.

Only after this, read implementation code, and only enough to confirm the
boundaries and flows you're about to draw.

### Delegation

For `/whiteboard map`, complete the first scout pass yourself and make an
inventory of the major architecture areas before delegating. Give every area a
clear, non-overlapping path scope; note its neighbors and the evidence sources
found. Do not let a delegate silently redefine or omit its scope. If a delegate
finds a distinct area outside the inventory, add it to the inventory and assign
it before finishing the map.

When the harness supports subagents, assign every inventoried area to a
subagent, using bounded batches if needed. Give each delegate its scope,
neighbors, evidence sources, the committed `HEAD` snapshot, and instructions to
return a compact summary—not raw file contents or map files—with responsibility,
key flows, decisions tagged with evidence and persistent receipts, and friction
or open questions. Delegates do not write map artifacts. The main mapper
reconciles their reports and writes the overview and region files using the
existing templates.

Before finishing, compare the full inventory with the output: every area must
have a mapped region or a justified Unexplored entry; no area may disappear, and
overlapping scopes, duplicate coverage, or conflicting reports must be surfaced
rather than silently merged. Preserve disagreements as open questions or
friction with their receipts. Check that rationale remains evidence-tagged and
every external receipt points to a path committed in `HEAD`. If delegation is
unavailable, cover the same inventory component by component yourself and apply
the same completeness and reconciliation checks.

### Full architecture map (`map`)

`/whiteboard map` builds the overview and maps every inventoried major area; it
does not stop after writing the overview. First write `docs/map/index.md` at
high altitude: the major components and their responsibilities, the boundaries
between them (process, network, trust, package), the one or two flows that
matter most, and the decisions that shape the whole system. Aim for something a
person could redraw on a whiteboard from memory after reading it twice. If a
detail wouldn't survive that test, it belongs in a region file, not the
overview.

Then write a `docs/map/<region-slug>.md` for each mapped area, link it from
`index.md`, and preserve each area's path boundary and evidence. End `index.md`
with an **Unexplored** list for any inventoried areas not mapped in this pass;
include their paths, rough size, why they might matter, and why they remain
unmapped. Do not leave an area out of both Regions and Unexplored. The list
remains the menu for zooms into deferred areas or deeper subregions.

### Topic map (`map <topic>`)

Resolve the topic to paths. If more than one boundary fits, confirm the intended
scope before writing.

Write `docs/map/<region-slug>.md` one layer deeper than its parent: internal
structure, the key flows through it, data structures and state, its decisions
with evidence, trust boundaries, and failure modes. Link it from `index.md` and
remove it from Unexplored.

If no overview exists yet, do a light scout (steps 2–5) just to bound the region
and understand its neighbors, write a minimal `index.md` containing only this
region's place in the system plus an Unexplored list, then write the topic map.

Regions can nest. A saved subregion gets its own file with `parent:` pointing at
the containing region. Don't go deeper than the user asked; the altitude model
only works if each layer stays readable.

### Choosing views

Pick the smallest view that makes each point clear, and place it next to the
short text it supports. Read `references/views.md` for the catalog (component
diagrams, sequence diagrams, call trees, shallow file trees, data shapes, state
machines, pseudocode). Use an HTML file only for a single concept too dense for
Mermaid, never as a second copy of the map.

### Friction log

Every region file (and `index.md`, for cross-cutting items) has an **Open
questions & friction** section. Add to it during scouting, topic mapping, and
refresh. Each entry is typed:

| Type            | What it captures                                                   | Usually found in |
| --------------- | ------------------------------------------------------------------ | ---------------- |
| `unexplained`   | A significant decision with no recorded why                        | scout, topic map |
| `confusing`     | Misleading names, surprising indirection, comment contradicts code | topic map        |
| `inconsistent`  | Two patterns doing the same job                                    | scout            |
| `stale-doc`     | A doc claim (README, docs, AGENTS.md) contradicts the code         | scout, topic map |
| `undocumented`  | A region or entry point that no doc covers                         | scout, topic map |
| `cleanup`       | Dead code, abandoned dependency, ancient TODO                      | any              |
| `suspected-bug` | A concrete scenario where the code looks wrong or unhandled        | topic map        |

The signal here is simple: if an agent with full read access struggled to
understand something, a new contributor will too. Keep entries to one line plus
a receipt. Don't fix anything.

A `suspected-bug` entry must name the triggering scenario, not just a feeling:
"two concurrent `Sync` calls both pass the `running` check before either sets it
(`sync/engine.go:Run`)", not "possible race in sync." Don't investigate further
or try to reproduce it; a suspected bug is a lead, and the map treats it as
unverified. Leave the verdict slot empty (see `references/templates.md`) so a
later verification pass can fill it in.

Handoffs use plain wording and nothing more; this skill depends on no other
tooling:

- When `unexplained` items accumulate, tell the user they are good candidates
  for decision records (ADRs) documenting the rationale.
- When `suspected-bug` items exist, tell the user these suspected bugs could be
  verified before anyone acts on them.

### Scout notes

Update `.map/scout.md` at the end of every full map, topic map, or refresh:
evidence sources found (records directory, useful PR labels or search terms),
dead ends to skip, generated or vendored paths to ignore, and leads not yet
followed. Store distilled findings only, never raw logs; the region frontmatter
and the Unexplored list carry the rest.

## Refresh

Check each region with `git merge-base --is-ancestor <mapped_at> HEAD` and
`git log --oneline <mapped_at>..HEAD -- <paths>`. Treat missing or divergent
history as stale and remap against HEAD. For each changed region with history,
read `git log <mapped_at>..HEAD -- <paths>` and the diff stat. Small changes:
update the affected sections in place and bump `mapped_at`. Large or structural
changes: remap the region. Either way:

- Keep `[stated]` evidence unless the change contradicts it; if it does, move it
  to friction as `inconsistent` and flag it for the user.
- Resolve `proposed: <branch>` entries as described below.
- If `paths` no longer match anything, the region was moved or deleted; find
  where it went via `git log --follow` or rename detection, and ask before
  rewriting the boundary.

## Docs write-back (`docs`)

Carry what the map learned back into the repo's own docs. Read
`references/docs.md` before starting; it covers inputs, targets, the comment
check, content rules, and the PR. In short:

1. **Check whether the map is shared:** `git ls-files docs/map` on the target
   branch and `git check-ignore docs/map`. If it isn't tracked, ask once whether
   to include the map in this PR or write self-contained docs, and keep the
   answer in chat until the user selects changes.
2. **Propose** every candidate change in chat, grouped by target file, each with
   a one-line summary and its source map entry. The user picks what to include.
   Nothing is written before that.
3. **Write** the selected changes in a `git worktree` on a new branch, as two
   commits: docs first, then comments. The comments commit must pass the comment
   check.
4. **Push and open a PR only on an explicit yes**, after showing the diff stat.
5. **Mark** each included friction entry `proposed: <branch>` in the map.

When a later `refresh` finds a proposed change reachable from HEAD, remove the
entry and upgrade its evidence: `[stated]` rationale and answered `unexplained`
decisions become `[documented: <path>]`. If the branch is gone and the change
never landed, reopen the entry.

Rationale that belongs in decision records is handed off by wording: tell the
user these are candidates for decision records (ADRs). If they'd rather not, it
goes into the repo's existing design-docs location instead.

Report changed files, the key finding and the recommended next direction.
