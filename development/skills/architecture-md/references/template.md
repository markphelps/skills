# The 11 sections

Adapted from the template at <https://architecture.md/>
([source](https://github.com/timajwilliams/architecture)). Use the headings
exactly as written. The text under each one says what to include and where the
evidence usually is; none of it belongs in the output.

Start the file with `# Architecture Overview` and two or three sentences: what
the system is, who or what uses it, and its overall shape (for example "a single
Go binary with an embedded web UI").

## 1. Project Structure

An annotated tree in a fenced block. Use real names, with a `#` comment on each
line:

```
my-project/
├── cmd/server/        # Process entry point: flags, wiring, shutdown
├── internal/
│   ├── api/           # HTTP handlers and route table
│   └── store/         # Postgres queries; the only package that writes SQL
├── migrations/        # Schema migrations, applied at startup
└── ARCHITECTURE.md    # This document
```

Cover every top-level source directory. Go deeper only where the next level
changes where someone would make an edit. Leave out routine dotfiles and
lockfiles. Say so when a directory is generated, vendored, or a mirror, because
an edit there is lost.

After the tree, add a **Where to make a change** table: five to ten common tasks
for this repo, each with the files to edit. Include files that must change
together, such as a schema, its migration, and a hand-written copy of its types.
Many readers will use nothing else in the document, so check each row against a
real example: `git show --stat` on a past commit that made the same kind of
change lists what had to move together. If a task touches more files than fit in
a row, put it in a short list below the table.

## 2. High-Level System Diagram

One diagram of actors, runtime components, stores, and external systems, with
labelled arrows. Use a Mermaid `flowchart` unless the repo already uses another
format; use plain text if there are only two or three boxes. Quote Mermaid
labels that contain punctuation: `api["API (Hono)"]`.

Keep it readable: about 20 arrows at most. When many components use the same
store, draw one arrow from the group that contains them. Keep an existing
sequence or state diagram if it is still accurate and says something the main
diagram does not.

Below it, describe the most important flow in a few numbered steps, naming the
file that handles each step. State the boundaries that matter: what runs in a
separate process, what is trusted, what is asynchronous. If only some commands
or routes take the described path, say which.

Say how the flow fails, too: what is retried, what the caller sees, and what
state is left behind.

## 3. Core Components

One numbered subsection per component (`### 3.1. <Name>`). In a web app these
are often the frontend and each backend service. In other projects they are the
command layer, the engine, the public API, a daemon, or a pipeline stage. Group
small helpers instead of listing each one.

For each component:

- **Location:** directory and entry file
- **Responsibility:** what it owns, and what it deliberately leaves to others
- **Technologies:** the ones that shape how you work in it
- **Interactions:** what calls it and what it calls
- **Deployment:** where it runs. If everything ships as one unit, say so once at
  the top of the section and leave this field out.

Include invariants that the code states or enforces, such as "all writes go
through `store/`". They prevent more mistakes than any other line in the file.

## 4. Data Stores

One numbered subsection per store: **Type**, **Purpose**, **Key schemas** (table
or collection names only), and **Migrations** (where they live and how they
run). Count databases, caches, queues, object storage, browser storage, and
files the program writes, such as config or state directories.

Evidence: migrations, ORM schemas, connection setup, platform bindings, file
writes. If there are none, say so in one line.

## 5. External Integrations / APIs

For each third-party service or API: **Purpose**, **Integration method** (SDK,
REST, webhook, OAuth, subprocess), **Location** in the code, and the names of
the environment variables that configure it. Say what happens when the service
is down if the code shows it.

Build-time tools belong in section 6 or 8.

## 6. Deployment & Infrastructure

- **Cloud Provider** or distribution channel (package registry, app store,
  Homebrew, release binaries)
- **Key Services Used**
- **CI/CD Pipeline:** workflow files, what triggers a release, what it publishes
- **Monitoring & Logging**

Evidence: Dockerfiles, infrastructure code, platform config, release workflows.
Hosting is often configured outside the repo, so "Not evident from the
repository" is common here.

## 7. Security Considerations

- **Authentication**, **Authorization**, **Data Encryption**, and **Key Security
  Tools/Practices**
- **Trust boundaries:** where untrusted input enters, and what validates it
- **Secrets:** how they reach the process, by name only

Describe only controls you found in code or config. Do not write "TLS in
transit" because the platform probably provides it. If you find what looks like
a vulnerability, put it in the report to the user and not in this file, which
may be public.

## 8. Development & Testing Environment

- **Local Setup Instructions:** required tools and the shortest working command
  sequence, or a link to CONTRIBUTING if it has one
- **Testing Frameworks:** what each suite covers, where it lives, how to run it
- **Code Quality Tools:** linters, formatters, type checks, hooks

Take commands from manifests, task files, and CI. The README's copy may be old.

## 9. Future Considerations / Roadmap

Known architectural debt and planned changes, each with its source: a roadmap,
decision record, TODO comment, or half-finished migration. Do not add your own
recommendations; readers would take them for team plans. If there is nothing,
write "None documented in the repository."

## 10. Project Identification

- **Project Name**
- **Repository URL:** from the git remote, as an `https://` URL with any
  credentials removed. If the remote is a fork, use the upstream URL from the
  manifest or README and mention the choice in your report.
- **Primary Contact/Team:** from CODEOWNERS, a maintainers file, or a manifest.
  Do not take a name or email address from git config or commit history.
- **Date of Last Update:** today, as `YYYY-MM-DD`

## 11. Glossary / Acronyms

Terms with a meaning specific to this project, especially names that differ from
their everyday sense or that appear in identifiers. Skip common industry terms
such as API or CI. If there are none, say so.
