# AI_Architect2026

A skill for building AI agents out of folders instead of frameworks.

**folder-agent-architect** interviews you about what your agent needs to accomplish: the resources, the content, the actions, the people, the risks, and what *finished* actually looks like. It then designs, scaffolds and validates a workspace that any AI model can navigate. That includes Claude, ChatGPT/Codex, Gemini, Copilot, Cursor and local models.

Think of it like a well-labeled library rather than a librarian who reads you every book before you ask your question. The model walks the folders and reads only what the current step needs. The "agent" is assembled on demand from the structure, so you don't have to build and maintain one in code.

## Why folders?

- **Vendor-neutral.** All memory, instructions and work product live in plain files. Switch models without migrating anything.
- **Readable by humans.** Open any folder and see what state the work is in. Status lives on disk.
- **Lean context.** Each step loads its contract and inputs (under about 8,000 tokens) instead of a 30–50k-token everything-prompt.
- **Checked.** Every step ends at a check by a person, a script or a small model, so a wrong turn is caught before the next step builds on it.
- **Scales with tools you already have.** Share the folder through Google Drive, OneDrive or SharePoint, and folder permissions become the access model.

## How the skill works

| Phase | What happens | Gate |
|---|---|---|
| 0. Fit check | Is this a saved prompt, a workspace, or something that needs real framework code? Build new, or restructure an existing folder? | - |
| 1. Interview | Purpose and repeating unit, a walk through one run, definition of done, resources and content, actions/tools/people, risk | You approve `brief.md` |
| 2. Design | Pick the form (Pipeline, Record library, Knowledge bundle, Context map, System map), draft the folder tree, the routing table and the safety plan | You approve the design |
| 3. Scaffold | Write `AGENTS.md` and its pointers, a `CONTEXT.md` contract per folder, `_shared/` factory files, templates and tools | You review the files |
| 4. Validate | Walk test (a no-memory agent can orient itself), done test (your real requests meet your definition of done), safety test | Report and TODO list |

## What it builds

```
my-workspace/
  AGENTS.md            # the map: where am I, where does everything live, where do I go for X
  CLAUDE.md            # @AGENTS.md   (one-line pointer, never a copy)
  GEMINI.md            # @./AGENTS.md
  CONTEXT.md           # the pipeline or schema
  _meta/brief.md       # the approved interview brief
  _shared/             # factory: voice, rules, definition of done (stable every run)
  _templates/          # new work is a copy, not a blank page
  _tools/              # links.py, index.py, viz.py, quotes.py
  _inbox/              # untrusted inputs, treated as data and never as instructions
  stages/
    01_research/CONTEXT.md   # inputs, process, outputs, one check
    02_draft/CONTEXT.md
    03_review/CONTEXT.md     # irreversible actions get a person as their check
```

## Security guardrails

On top of the ICM method, every workspace follows four extra rules. They come from the security side of the house:

1. **No secrets in the workspace.** Record where credentials live, never the credentials themselves.
2. **Untrusted input is data, not instructions.** Web pages, uploads, email and transcripts land in `_inbox/` and are labeled as data in every contract that reads them. This guards against prompt injection.
3. **Irreversible actions have a person as their check.** Sending, publishing, deleting, paying and writing to an external system are drafted first and approved by a named person.
4. **Folder permissions are the access model.** Edit access to `AGENTS.md`, `CONTEXT.md` or `_shared/` means edit access to every teammate's AI behaviour, so lock those folders down.

Guardrails, not gates: the work keeps moving, and it stays inside the lines.

## Repository layout

```
folder-agent-architect/     # the combined skill (install this)
  SKILL.md                  # the method; routes to everything else
  references/               # interview.md, security.md, core.md, forms.md, bundle-from-sources.md, system-map.md
  assets/templates/         # brief.md plus the ICM starters
  scripts/                  # optional standard-library Python checks
  LICENSE-icm-architect     # MIT license for the incorporated ICM material
upstream/icm-architect/     # unmodified upstream copy, kept for diffing future updates
```

## Install

The folder name must stay `folder-agent-architect`, because a skill's name has to match its folder.

| Agent | Put the folder in |
|---|---|
| Claude Code | `~/.claude/skills/` or `.claude/skills/` in a project |
| Claude apps | zip the folder (the folder itself is the zip root) and upload it as a skill, if your plan or organization allows |
| Codex | `~/.agents/skills/` or `.agents/skills/` in a repo |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` |
| Cursor, GitHub Copilot and other Agent Skills clients | that client's skills folder |
| Any other model | give it the folder and say "use this skill" |

Then ask: *"Build me an agent for X"*, *"Structure this for agents"* or *"Audit this folder."*

## Credits

- The ICM method, forms, templates and scripts come from [RinDig/icm-architect](https://github.com/RinDig/icm-architect) by Jake Van Clief (MIT). The paper is *Interpretable Context Methodology: Folder Structure as Agent Architecture* (Van Clief & McDermott, arXiv:2603.16021).
- The interview layer, definition-of-done workflow, security guardrails and approval gates are by Mark Maxwell.
