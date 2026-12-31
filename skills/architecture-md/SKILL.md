---
name: architecture-md
description: >-
  Generate or refresh an ARCHITECTURE.md at the root of any repository,
  following the 11-section template from https://architecture.md/, with every
  statement checked against the code. Use whenever the user asks for an
  ARCHITECTURE.md, an architecture doc or architecture overview file for a repo,
  mentions architecture.md or its template, wants a committed document that
  helps agents or new contributors understand a codebase quickly, or says an
  existing ARCHITECTURE.md is stale. Not for a single design decision (use an
  ADR), a proposed design for something unbuilt, or a conversational code tour.
---

# ARCHITECTURE.md

Write one file that answers "where do I make a change, and what will it affect?"
for someone who has never seen the repo. The reader is often an agent that will
trust the file without checking it, so a wrong statement costs more than a
missing one.

The output is `ARCHITECTURE.md` at the repo root, or at the root of the package
the user names. Change nothing else.

## 1. Check for an existing file

Look for an architecture doc first (`ARCHITECTURE.md` in any case, or one under
`docs/`), then pick a mode:

- **None at the target path:** create the file. If one exists elsewhere, use it
  as a source and mention it in your report.
- **Already follows the template:** refresh it. Verify each statement, edit what
  is wrong, add what is missing, and leave correct prose alone so the diff shows
  only real changes.
- **Has another structure:** someone chose it. If the user asked for the
  template, restructure and carry over every fact that is still true, including
  rationale and invariants the code cannot show. Extra material such as state
  diagrams, protocols, or rule tables goes in section 2 if it describes flow and
  in the matching section 3 component otherwise. If they only asked for an
  update, keep the structure and correct the content.

## 2. Investigate

Start with what the repo tracks (`git ls-files`), so build output and local
files stay out of the document. Then read in this order, because each step tells
you what to look for in the next:

1. **Intent:** README, CONTRIBUTING, AGENTS.md / CLAUDE.md, decision records.
   These are claims to verify.
2. **Shape:** manifests, workspace files, Dockerfiles, infrastructure code, CI
   workflows. These show what gets built, and where it runs.
3. **Entry points:** `main` files, server bootstrap, route tables, CLI command
   registration, exported modules, queue consumers, scheduled jobs.
4. **Flow:** follow at least one important request or command from its entry
   point to its side effect. This is what makes the diagram true; a directory
   listing cannot tell you which component calls which.
5. **Edges:** schemas and migrations, outbound clients, environment variable
   names, auth middleware, logging and metrics setup.

When documents and code disagree, write what the code does and put the
disagreement in your report. A dependency in a manifest is not proof of use, so
find the call site before you list it as a component or integration.

In a large repo, outline files by their exports first and read in full only what
the traced flow touches. For a large monorepo, give each major area to a
read-only subagent if you have them, and ask for facts with file paths. Follow
the cross-area flow yourself.

Read environment variable names from example files and code. Do not open real
`.env` files, and never copy a secret, token, or credential into the document.

## 3. Write

Read `references/template.md` for the 11 sections, the fields each one needs,
and where to find the evidence. Keep all 11 numbered headings in order, even
when one does not apply: agents and tools rely on the fixed outline, and "None:
this library stores nothing" is useful information.

Inside a section, fit the content to the project. The template assumes a web app
with a frontend and backend. For a CLI, library, mobile app, or data pipeline,
replace the subsections of section 3 with the project's real components.

- **Name real things.** Give the path, module, or command for each component.
  "`src/queue/worker.ts` retries failed sends" helps; "robust background
  processing" does not.
- **Mark the unknown.** Write "Not evident from the repository" when the code
  cannot answer, such as hosting that is configured in a dashboard. Do not fill
  the gap with what similar projects do.
- **Do not guess at reasons.** State why something was built a certain way only
  when a comment, commit, or doc says so.
- **Prefer facts that last.** Skip line numbers, counts, and patch versions.
  They go stale with the next commit and make the whole file look unreliable.
- **Stay short enough to load.** Aim for under 300 lines. Agents pay for this
  file in every session that reads it. State each fact once, in the section that
  owns it, and leave out a field that would only repeat another section. When
  you restructure an existing document, keeping its true facts matters more than
  the limit.
- **Drop the template's instructions.** No bracketed placeholders, "e.g." hints,
  or "this section provides" introductions.

## 4. Verify

Check the form first:

- All 11 numbered headings are there, in order, and none is empty.
- No bracketed placeholders or template hints remain, and the date is real.
- Every path in the tree, text, and links exists. Test them against the repo in
  one shell command instead of trusting memory. Routes and package names can
  look like paths, and build output may be named but untracked.
- Every top-level directory that matters is mentioned.
- No secret, token, or credential appears, including inside a URL.

Then check that the statements are true:

1. **Test every absolute.** Search your draft for "only", "all", "every", "any",
   "never", "always", "cannot", and "none", and look for the exception in the
   code: the one tool that skips the shared path, the read-only route with a
   weaker guard, the fallback when a variable is unset. Overstated rules are the
   most common error in these documents, and readers act on them. Narrow the
   statement or name the exception.
2. Every file you credit with a behavior contains that behavior. Open it; do not
   infer it from the file's name.
3. Every arrow in the diagram matches a call, query, or message you saw in the
   code, and its direction is right.
4. Every component, store, and integration in the diagram is described in the
   text. Minor integrations can appear in the text alone.
5. Security and deployment statements each trace to a file. These are the
   easiest to assume and the most harmful to get wrong.

Finally, get a second reader, because an author rereading their own draft misses
errors that a fresh reader finds. If you can start a subagent, give one the repo
path and the document, without your notes, and ask it to find statements that
the source contradicts, each with a file and line. Ask it to cover the flow,
security, deployment, and integration statements, the change table, and the
diagram arrows, and to edit nothing. Confirm each finding in the source
yourself, then correct the document. One pass is enough. If you cannot start a
subagent, do the same check yourself, going from source to document rather than
rereading the prose.

Render Mermaid diagrams if a renderer is already available. If not, say in the
report that you did not.

If the repo has a Markdown formatter or linter installed, run it on this file
only.

## 5. Report

Keep it brief:

- The path, and whether you created, refreshed, or restructured the file. When
  you restructured, name anything you removed and why.
- Places where existing docs disagree with the code.
- Bugs you noticed while reading. Report them; do not fix them.
- The "Not evident" gaps the user could fill in, as short questions.
- If AGENTS.md or CLAUDE.md does not mention the file, suggest a one-line
  pointer so that agents find it. Suggest it; do not edit those files.

Leave the change uncommitted unless the user asked for a commit.
