# AI-DOS Obsidian

A reusable, Git-backed workspace that combines:

- an **AI Development Operating System (AI-DOS)** for persistent project context;
- an **Obsidian vault** for personal knowledge and work management; and
- a governed **LLM Wiki** that compounds knowledge from immutable sources.

The repository is designed for long-running projects where AI agents must preserve
architecture, coding rules, decisions, task state, source provenance, and lessons
across sessions instead of relying only on chat history.

## Table of contents

- [What this project solves](#what-this-project-solves)
- [Core architecture](#core-architecture)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Use this system for a new project](#use-this-system-for-a-new-project)
- [Add this system to an existing project](#add-this-system-to-an-existing-project)
- [Configure a project before implementation](#configure-a-project-before-implementation)
- [Use AI-DOS with an AI agent](#use-ai-dos-with-an-ai-agent)
- [Use the Obsidian vault](#use-the-obsidian-vault)
- [Use the LLM Wiki](#use-the-llm-wiki)
- [Daily operating workflow](#daily-operating-workflow)
- [Templates](#templates)
- [Git workflow](#git-workflow)
- [Verification](#verification)
- [Safety and maintenance rules](#safety-and-maintenance-rules)
- [Troubleshooting](#troubleshooting)
- [Frequently asked questions](#frequently-asked-questions)

## What this project solves

AI-assisted development often becomes stateless:

- a new chat does not know earlier architectural decisions;
- an agent may refactor unrelated code or repeat an old mistake;
- build, test, API, and database conventions are forgotten;
- handoffs depend on a long conversation instead of repository evidence;
- raw research is repeatedly summarized without accumulating durable knowledge.

AI-DOS moves the important context into version-controlled files. A new agent reads
the project memory before it acts, follows a defined workflow, makes minimal changes,
verifies the result, and records only the memory affected by the task.

The Obsidian and LLM Wiki layers add a navigable knowledge system beside the
engineering memory. Obsidian is the interface, Markdown is the storage format, Git
is the audit trail, and the AI agent is the maintainer.

## Core architecture

The repository contains two complementary memory systems.

### 1. AI-DOS project memory

`AGENTS.md` is the entry point for AI agents. It defines the constitution, required
reading order, change discipline, and verification expectations.

The `.ai/` directory contains structured project memory:

| File | Purpose |
|---|---|
| `.ai/PROJECT.md` | Purpose, users, scope, constraints, and success criteria |
| `.ai/ARCHITECTURE.md` | Components, boundaries, dependencies, and data flow |
| `.ai/CODING_RULES.md` | Project commands, style, encoding, and definition of done |
| `.ai/API.md` | API contracts and external integrations |
| `.ai/DATABASE.md` | Data model, invariants, migrations, and recovery policy |
| `.ai/DECISIONS.md` | Long-lived Architecture Decision Records |
| `.ai/BUGS.md` | Confirmed bugs, root causes, fixes, and regression coverage |
| `.ai/TODO.md` | Confirmed current and future work |
| `.ai/CHANGELOG.md` | Completed and verified changes |
| `.ai/HANDOFF.md` | Current state for the next session |
| `.ai/WORKFLOW.md` | Orient, define, change, verify, record, and report workflow |

### 2. Obsidian LLM Wiki

The Wiki follows a three-layer model:

1. **Raw sources** in `50 Wiki/raw/` are immutable after ingest.
2. **Synthesized Wiki pages** in `50 Wiki/` integrate knowledge across sources.
3. **Schema governance** in `50 Wiki/SCHEMA.md` defines conventions and workflows.

Every Wiki session starts by reading:

1. `50 Wiki/SCHEMA.md`
2. `50 Wiki/index.md`
3. the latest 20–30 entries in `50 Wiki/log.md`

## Repository structure

```text
.
├── AGENTS.md
├── README.md
├── .ai/
│   ├── PROJECT.md
│   ├── ARCHITECTURE.md
│   ├── CODING_RULES.md
│   ├── API.md
│   ├── DATABASE.md
│   ├── DECISIONS.md
│   ├── BUGS.md
│   ├── TODO.md
│   ├── CHANGELOG.md
│   ├── HANDOFF.md
│   └── WORKFLOW.md
├── .obsidian/
│   ├── app.json
│   ├── core-plugins.json
│   ├── daily-notes.json
│   └── templates.json
├── 00 Home.md
├── 01 Inbox/
│   └── Inbox.md
├── 02 Daily/
│   └── Daily Notes.md
├── 10 Projects/
│   └── Projects.md
├── 20 Areas/
│   └── Areas.md
├── 30 Resources/
│   └── Resources.md
├── 40 Archive/
│   └── Archive.md
├── 50 Wiki/
│   ├── SCHEMA.md
│   ├── index.md
│   ├── log.md
│   ├── comparisons/
│   ├── queries/
│   ├── _archive/
│   └── raw/
│       └── assets/
├── 90 Templates/
│   ├── Daily Note.md
│   ├── Project Note.md
│   ├── Meeting Note.md
│   ├── Wiki Page.md
│   └── Raw Source.md
└── 99 Attachments/
```

## Requirements

Required:

- [Git](https://git-scm.com/)
- [Obsidian](https://obsidian.md/)
- an AI coding agent that can read and modify local files, such as Codex

Optional:

- a GitHub account for backup, version history, and collaboration;
- Obsidian Web Clipper for capturing web sources.

No community plugin is required. Do not install one unless the vault owner explicitly
approves it.

## Quick start

### 1. Clone the repository

```powershell
git clone https://github.com/suphotsudsee/ai-dos-obsidian.git
Set-Location ai-dos-obsidian
```

### 2. Open it as an Obsidian vault

1. Open Obsidian.
2. Select **Open folder as vault**.
3. Choose the cloned `ai-dos-obsidian` directory.
4. Open `00 Home.md`.

The committed configuration sets:

| Setting | Value |
|---|---|
| New note location | `01 Inbox` |
| Daily note location | `02 Daily` |
| Daily note format | `YYYY-MM-DD` |
| Daily note template | `90 Templates/Daily Note` |
| Templates folder | `90 Templates` |
| Obsidian attachment folder | `50 Wiki/raw/assets` |
| Internal link format | Obsidian wikilinks |
| Automatic link updates | Enabled |
| Live Preview | Enabled |
| Line numbers | Enabled |

`99 Attachments/` remains available for files you organize manually.

### 3. Open the folder in your AI coding agent

Start with:

```text
Read AGENTS.md and every required .ai file before doing any work.
Summarize the current project state, active tasks, constraints, and risks.
Do not modify files yet.
```

## Use this system for a new project

Use a separate copy for every project. Do not share one `.ai/` directory between
unrelated projects because each project needs independent memory.

### Option A: clone and repurpose the repository

```powershell
git clone https://github.com/suphotsudsee/ai-dos-obsidian.git MyProject
Set-Location MyProject
git remote remove origin
```

Create an empty GitHub repository for the new project, then connect it:

```powershell
git remote add origin https://github.com/OWNER/NEW-REPOSITORY.git
git push -u origin main
```

After copying:

1. replace project-specific content in `.ai/PROJECT.md`;
2. describe the confirmed architecture in `.ai/ARCHITECTURE.md`;
3. add real commands to `.ai/CODING_RULES.md`;
4. reset `.ai/TODO.md` to the new project's work;
5. reset `.ai/HANDOFF.md` to the new project's current state;
6. adapt `50 Wiki/SCHEMA.md` to the new knowledge domain;
7. replace example raw sources and Wiki pages if they are unrelated;
8. retain the constitutions, templates, folder structure, and verification rules.

Do not blindly retain decisions, bugs, or domain facts from this repository. Those
files must describe the new project, not the template.

### Option B: copy the framework without Git history

Create a new project folder, then copy:

```text
AGENTS.md
.ai/
.obsidian/
00 Home.md
01 Inbox/
02 Daily/
10 Projects/
20 Areas/
30 Resources/
40 Archive/
50 Wiki/
90 Templates/
99 Attachments/
.gitattributes
```

Initialize a new repository:

```powershell
Set-Location C:\path\to\MyProject
git init
git add .
git commit -m "Establish AI-DOS Obsidian workspace"
```

Before copying into a non-empty directory, inspect existing files and merge conflicts
manually. Never overwrite an existing `AGENTS.md`, `.obsidian/`, `.ai/`, or note
without reviewing or backing it up.

## Add this system to an existing project

For an existing codebase:

1. inspect the repository and current `git status`;
2. back up or commit current changes;
3. check for existing agent instruction files and Obsidian configuration;
4. copy only files that do not conflict;
5. merge instructions instead of replacing them;
6. ask an agent to populate project memory from repository evidence;
7. review the generated memory before allowing implementation changes.

Recommended first prompt:

```text
Read AGENTS.md and inspect the existing repository, configuration, tests,
API definitions, database schema, and documentation.

Populate the .ai project memory using evidence from the repository.
Preserve the existing architecture and coding conventions.
Mark unknown product information as TBD instead of guessing.

Do not modify application code during this documentation pass.
Report every file you propose to update before editing.
```

## Configure a project before implementation

Do not begin application implementation while critical project information remains
unknown. Define at least:

- the problem and intended users;
- in-scope and out-of-scope behavior;
- measurable success criteria;
- the technology stack;
- system components and boundaries;
- data ownership and external integrations;
- security and privacy constraints;
- install, development, test, lint, and build commands;
- deployment environments and rollback expectations.

Bootstrap prompt:

```text
Before writing code, read AGENTS.md and all required .ai files.

Project idea:
[describe the problem]

Users:
[describe the users]

Required outcomes:
[list measurable outcomes]

Technology constraints:
[list constraints or write "not decided"]

First inspect the repository, separate facts from assumptions, and update
PROJECT.md. Then propose the smallest suitable architecture.
Do not implement application code until the requirements and architecture
are sufficiently defined.
```

## Use AI-DOS with an AI agent

### Start every session

```text
Read AGENTS.md and the required .ai files first.
Read the current git status and preserve existing user changes.

Task:
[describe the task]

Acceptance criteria:
[describe the expected result]

Before editing, report:
- current evidence or root cause;
- files that should change;
- files that should not change;
- impact and risks;
- rollback plan;
- verification plan.
```

### During implementation

The agent should:

- diagnose before changing code;
- choose the smallest patch that resolves the root cause;
- preserve architecture and public contracts;
- avoid unrelated refactors;
- maintain UTF-8 and LF line endings;
- inspect the diff throughout the task;
- run focused verification before broader checks.

### End every session

```text
Verify the work according to .ai/WORKFLOW.md.
Review the complete diff for unrelated changes and encoding damage.
Update only the project-memory files affected by this task.
Update HANDOFF.md with the exact current state and unresolved work.
Report checks that ran, checks that did not run, and remaining risks.
```

### Which memory file should change?

| Event | Update |
|---|---|
| Scope, users, environment, or goals change | `.ai/PROJECT.md` |
| Components, boundaries, or data flow change | `.ai/ARCHITECTURE.md` |
| Project commands or coding rules change | `.ai/CODING_RULES.md` |
| API contract changes | `.ai/API.md` |
| Schema, migration, or data invariant changes | `.ai/DATABASE.md` |
| Long-lived technical decision is made | `.ai/DECISIONS.md` |
| Confirmed bug is diagnosed or resolved | `.ai/BUGS.md` |
| Work is added, completed, or reprioritized | `.ai/TODO.md` |
| Verified work is completed | `.ai/CHANGELOG.md` |
| Work pauses or changes hands | `.ai/HANDOFF.md` |

## Use the Obsidian vault

The work-management structure follows a practical PARA-style flow.

### Home

`00 Home.md` links to every major section and summarizes the workflow. Use it as the
default starting note.

### Inbox

Put new ideas, unclassified notes, and incoming tasks in `01 Inbox/`. Review it
regularly and move each item to its proper destination.

### Daily Notes

Use Obsidian's **Open today's daily note** command. Daily notes are created in
`02 Daily/` with a `YYYY-MM-DD` filename and the Daily Note template.

Use daily notes for:

- today's focus;
- tasks;
- observations and meeting fragments;
- a short end-of-day review.

Promote durable information out of daily notes into Projects, Areas, Resources, or
the Wiki.

### Projects

Use `10 Projects/` for work with a defined outcome and completion condition. Start
with `90 Templates/Project Note.md`.

### Areas

Use `20 Areas/` for ongoing responsibilities without a fixed completion date.

### Resources

Use `30 Resources/` for general references and interests that do not require the
provenance and maintenance rules of the LLM Wiki.

### Archive

Move completed or inactive material to `40 Archive/`. Preserve useful history instead
of deleting it.

### Attachments

- Obsidian-created attachments go to `50 Wiki/raw/assets/`.
- Manually organized general files go to `99 Attachments/`.

## Use the LLM Wiki

The complete source of truth is `50 Wiki/SCHEMA.md`. The instructions below are a
working overview, not a replacement for the schema.

### Raw sources

Create raw source records in `50 Wiki/raw/` using
`90 Templates/Raw Source.md`.

Every ingested raw source must contain:

```yaml
---
title: Source title
type: raw-source
source_url: https://example.com/source
ingested: YYYY-MM-DD
sha256: BODY_SHA256
immutable: true
---
```

The SHA-256 is calculated from the UTF-8 body after the closing YAML delimiter.
`.gitattributes` preserves LF line endings so the hash remains stable across operating
systems.

After `immutable: true`, do not edit the source body or metadata. If the upstream
source changes, create a new revision and link it to the previous source.

Recommended ingest prompt:

```text
Read 50 Wiki/SCHEMA.md, 50 Wiki/index.md, and the latest 20–30 entries
in 50 Wiki/log.md.

Ingest this source:
[path or URL]

Before changing the Wiki:
- verify provenance;
- create the raw source record;
- calculate and verify the body SHA-256;
- search for existing canonical pages and synonyms;
- identify contradictions and uncertainty.

Then update the smallest necessary set of Wiki pages, add every new page
to index.md, and append the ingest action to log.md.
Do not modify an immutable raw source.
```

### Synthesized Wiki pages

Wiki pages must use:

```yaml
---
title: Page title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: concept
tags:
  - taxonomy-tag
sources:
  - "[[Raw Source]]"
confidence: low
contested: false
---
```

Create a new page only when:

- the topic is a major axis of at least one source; or
- it appears substantially in at least two sources; and
- no existing canonical page already covers it.

New pages should have at least two outbound wikilinks when possible. Every new page
must be added to `50 Wiki/index.md`.

### Contradictory information

Never silently replace one claim with another. Keep both positions, cite the source
for each, set:

```yaml
contested: true
```

Then append the contradiction and action to `50 Wiki/log.md`.

### Query the Wiki

```text
Read SCHEMA.md, index.md, and the latest 20–30 log entries.
Answer this question using the relevant Wiki pages and raw sources:
[question]

Separate source facts, synthesis, uncertainty, and conflicting evidence.
If the answer has durable value, save it under 50 Wiki/queries/,
add it to index.md, and append the action to log.md.
```

### Lint the Wiki

Run a periodic health check:

```text
Read SCHEMA.md, index.md, and the latest 20–30 log entries.
Lint the entire Wiki for:
- broken wikilinks;
- orphan pages;
- pages missing required frontmatter;
- pages absent from index.md;
- stale or weakly sourced claims;
- duplicate concepts and near-duplicate filenames;
- contradictions that are not marked contested;
- raw sources whose body hash no longer matches.

Do not make semantic corrections without evidence.
Report findings, apply only safe fixes, and append the lint action to log.md.
```

## Daily operating workflow

### Beginning of day

1. Open `00 Home.md`.
2. Open today's Daily Note.
3. Review `01 Inbox/Inbox.md`.
4. Review active projects and `.ai/TODO.md`.
5. Ask the AI agent to read `AGENTS.md` before assigning work.

### During the day

1. Capture quickly in Inbox or the Daily Note.
2. Keep project decisions in the project memory, not only in chat.
3. Add research as raw sources before synthesizing it.
4. Use Obsidian wikilink syntax for notes inside the vault.
5. Use normal Markdown links for external websites.

### End of day or session

1. Process important Inbox items.
2. Update active project notes.
3. Update `.ai/HANDOFF.md`.
4. Run relevant verification.
5. Review `git diff`.
6. Commit a coherent set of changes.

## Templates

| Template | Use |
|---|---|
| `Daily Note.md` | Focus, tasks, notes, and daily review |
| `Project Note.md` | Outcome, scope, acceptance criteria, tasks, and risks |
| `Meeting Note.md` | Objective, agenda, notes, decisions, and actions |
| `Wiki Page.md` | Governed synthesized Wiki page |
| `Raw Source.md` | Provenance and immutable raw-source record |

Obsidian's core Templates plugin is configured to use `90 Templates/`.

## Git workflow

For a simple personal vault using only `main`:

```powershell
git status
git diff
git add .
git commit -m "Describe the completed change"
git push origin main
```

Before `git add .`, inspect the status and ensure you are not committing:

- secrets or credentials;
- private data that should not be published;
- `.obsidian/workspace.json` from a local machine;
- unrelated generated files;
- modified raw sources marked immutable.

For team or high-risk work, use feature branches and pull-request review even though
the repository can operate with only `main`.

## Verification

### Validate Obsidian JSON on PowerShell

```powershell
Get-ChildItem .obsidian -Filter *.json | ForEach-Object {
    Get-Content -LiteralPath $_.FullName -Raw -Encoding utf8 |
        ConvertFrom-Json |
        Out-Null
}
```

No output means all JSON files parsed successfully.

### Check the Git diff

```powershell
git diff --check
git status --short
git diff
```

### Vault verification checklist

- all required folders and index notes exist;
- `00 Home.md` links to every main section;
- internal wikilinks resolve;
- templates contain only intentional placeholders;
- JSON configuration parses;
- new notes go to `01 Inbox`;
- Daily Notes use `02 Daily`, `YYYY-MM-DD`, and the Daily Note template;
- Templates uses `90 Templates`;
- Obsidian attachments use `50 Wiki/raw/assets`;
- `99 Attachments` remains available;
- automatic link updates, Live Preview, and line numbers are enabled;
- no unauthorized community plugin is configured;
- no foreign `workspace.json` is committed;
- Markdown and JSON remain UTF-8 with LF endings;
- raw-source body hashes match their declared SHA-256 values.

## Safety and maintenance rules

- Never delete or overwrite an existing file without a backup or explicit approval.
- Treat existing architecture and public contracts as correct until evidence proves
  otherwise.
- Diagnose a bug before applying a fix.
- Prefer the smallest change that satisfies the acceptance criteria.
- Do not perform unrelated refactors.
- Do not put tokens, passwords, secrets, or unnecessary personal data in `.ai/`,
  notes, logs, or Git history.
- Do not edit immutable raw sources.
- Do not silently remove conflicting claims.
- Do not copy `.obsidian/workspace.json` between machines.
- Do not install community plugins without authorization.
- Keep `index.md` current and `log.md` append-only.
- Back up or commit before structural changes.

## Troubleshooting

### Files are not visible on GitHub

Check the current branch:

```powershell
git branch --show-current
git status -sb
git remote -v
```

If changes are committed only to another branch, merge that branch into `main` or
select the branch from GitHub's branch menu.

### Obsidian does not use the configured folders

1. confirm that the repository root was opened as the vault;
2. check `.obsidian/app.json`;
3. verify Daily Notes and Templates core plugins are enabled;
4. close and reopen Obsidian after changing configuration.

### Daily Notes do not use the template

Verify:

- folder: `02 Daily`
- date format: `YYYY-MM-DD`
- template: `90 Templates/Daily Note`

### Internal links are broken

- use the exact note filename or a valid path;
- prefer Obsidian wikilink syntax for internal notes;
- check renamed files and automatic link updates;
- inspect `50 Wiki/index.md` for the canonical page name.

### Raw-source hash does not match

Do not overwrite the stored hash immediately.

1. confirm whether line endings or encoding changed;
2. confirm the hash was calculated from the body only;
3. check Git history for accidental edits;
4. restore the immutable source if it was changed;
5. create a new revision if the upstream source legitimately changed;
6. append the incident and resolution to `50 Wiki/log.md`.

### Thai text appears corrupted

- stop editing the affected file;
- confirm the editor uses UTF-8;
- inspect Git history for the last valid version;
- avoid converting Thai text into escape sequences;
- restore the file before continuing other changes.

## Frequently asked questions

### Is Obsidian required for AI-DOS?

No. AI agents can use `AGENTS.md` and `.ai/` without Obsidian. Obsidian provides a
convenient interface for navigating notes and the Wiki.

### Is an AI agent required for the vault?

No. All files are standard Markdown, YAML, and JSON. The AI agent mainly reduces the
maintenance burden of synthesis, cross-linking, bookkeeping, and handoff updates.

### Is this a RAG system?

No embedding or retrieval service is included. The Wiki compiles useful knowledge
into persistent, interlinked pages. A search or RAG layer can be added later if the
vault grows beyond what `index.md` and text search can handle.

### Can I change the folder structure?

Yes, but update:

- `.obsidian` configuration;
- `00 Home.md`;
- templates and wikilinks;
- `AGENTS.md`;
- `.ai/ARCHITECTURE.md`;
- `50 Wiki/SCHEMA.md`;
- this README.

Run a link and configuration verification afterward.

### Can I use another language?

Yes. Keep technical names and folder paths consistent. Preserve UTF-8 and update the
language convention in `50 Wiki/SCHEMA.md`.

### Can I add community plugins?

Yes, only after the vault owner approves the plugin and its security, portability,
and maintenance impact. The baseline intentionally uses core plugins only.

## Credits

The LLM Wiki architecture is inspired by Andrej Karpathy's
[LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):
raw sources, an incrementally maintained synthesized Wiki, and a schema that governs
the agent's behavior.

## License

No license has been declared yet. Add a `LICENSE` file before assuming permission to
redistribute this repository beyond uses allowed by applicable law.
