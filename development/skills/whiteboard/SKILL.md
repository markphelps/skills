---
name: whiteboard
description: >-
  Use when the user explicitly invokes /whiteboard for a guided codebase
  walkthrough, to trace a flow, explore a subsystem, or maintain an architecture
  map.
disable-model-invocation: true
---

# Whiteboard

Give the user a mental model they can build on, one layer per turn. Start
explaining immediately. Never quiz, grade, or ask them to prove they understand.
Ask for direction only when it would change what you investigate.

## First view

On `/whiteboard`, give a read-only tour in chat. No setup, files, or edits. If
the user names a topic or asks a question, start there with just enough context
to place it. If resuming, reuse the current overview or a relevant saved map
after checking its revision. Don't make the user build a map first.

For an unfamiliar system, do **one shallow pass**:

1. Check the revision, workspace/build manifests and entry points. Skip
   generated trees and vendored code. Use docs for leads, not proof.
2. Launch 2–3 read-only subagents in parallel with distinct questions about the
   same snapshot. For example, have one trace a typical input from its entry
   point to the first meaningful result, another check runtime boundaries
   against configuration, and a third inspect a state change or test. Give each
   a starting path, a stopping point and a handful of files to sample. Ask for
   at most 150 words: responsibility, handoff, source anchors, uncertainty and
   one promising next stop. No recursive delegation. Without agents, sample the
   same slices yourself.
3. Reconcile the reports into one explanation, not a directory listing. Check
   the critical handoff in source. Distinguish imports from runtime calls and
   declared configuration from actual use. Flag conflicting or missing evidence
   rather than expanding the scan until everything is covered.

Explain what the system does, who uses it, and how its parts cooperate on one
concrete example. Keep the first view to about a screen. Save internals for
later. A short arrow chain often beats a diagram; see `references/views.md` only
if a different view would clarify a relationship.

## Follow the user's lead

End each view with a few distinct places to go, usually 2–4. Name each by what
it does and what the user would learn. Recommend **one** with a reason based on
their goal or the dependency that explains the most. Then stop. A suggestion is
not permission to investigate the next layer.

> I'd follow **job dispatch** next: it explains how a saved job reaches a
> worker. Or look at **recovery** to see what happens if that worker stops.

Accept a name, number, “your pick”, or any question. No command syntax needed.

- **Deeper:** Show a short breadcrumb. Trace only the chosen slice from input
  through the key decision or state change to its observable result. Check the
  guard at the call site: show when a step runs and when it is skipped. Don't
  turn a conditional path into an unconditional arrow. Explain how the result
  feeds the parent. At function level, use a concrete value, branch or test
  case. Repeat the choice pattern at this new scale. At a leaf, offer a caller,
  contrasting case or way back instead of inventing layers.
- **Sideways:** Follow the shared call, event or data across the boundary.
  Explain what crosses it and how the receiver uses it. Keep the point of
  departure so “back” returns there; “up” goes to the containing area. If two
  steps share a caller, show the return to that caller rather than implying the
  first step invokes the second.
- **Overview:** Restore the original picture from notes, mark the path visited
  and connect the new finding to it. Don't restart discovery.
- **Direct question:** Answer first, without forcing a menu or changing focus
  for a brief aside. Let the user skip levels or stop at any time.

Keep compact conversation notes: revision, overview, current path and history,
last choices, verified handoffs with `path:symbol` anchors, and open leads.
Retain these across context summaries, not raw reports. Reuse them on revisits.
If sources change, recheck affected edges. Delegate again only for independent
unknowns inside the chosen slice, with the same limits as above.

Ground each important step in a navigable source reference. Distinguish what the
code shows from what you ran. Never invent intent: cite a record or commit for
documented reasons, label inference, and say what's still unknown.

## Explicit tools

`/whiteboard zoom <topic>` is a conversational deep dive. Only write artifacts
on an explicit request: `/whiteboard map` for a full saved map, `map <topic>`
for one region, `refresh` for stale maps, or `docs` for a proposed docs change.
Read `references/mapping.md` only for these operations. For maintainer checks,
see `references/testing.md`.
