# Interview: question bank and how answers become structure

The structure is already present in how the person describes their work. Your job is to surface it, not impose one. Ask 2–4 questions per round, skip anything already answered, and ask for real examples in the user's own words.

## 1. Purpose and repeating unit
- What is this work, in one or two sentences? Who is it for: you, a team, clients, students?
- What is the repeating unit of work: an episode, a client, a report, a person, a deal?
- What are the 5–10 things you'll ask for most often? Give them exactly as you'd type them.

**Becomes:** the identity line in `AGENTS.md`, the choice of form, and the rows of the routing table.

## 2. Walk one run
- Take me through one run from start to finish.
- Where do you stop and check something before continuing?
- What do you always verify before anything ships?

**Becomes:** pauses become numbered stage boundaries, and "I always check X before Y" becomes that stage's `## Check`.

## 3. Definition of done
- What artifact leaves the workspace? Describe its format, length and destination.
- Who approves it, and what are they looking for?
- Show me one result you were proud of. Show me one that missed the mark, and say why.
- A month from now, how will you know this setup is working?

**Becomes:** `_shared/definition-of-done.md`, the `examples/` folders, and the done test in Phase 4.

## 4. Resources and content
- What already exists, and where: docs, decks, templates, brand assets, transcripts, sheets, websites?
- What knowledge lives only in your head: rules, voice, judgment calls?
- What stays the same every run, and what is new every run?
- Which things accumulate a record each: clients, students, jobs, sessions?
- Should anything be fetched or crawled to seed the workspace?

**Becomes:** what stays the same goes to `_shared/` (the factory). What's new every run goes to `output/` (the product). Records become shelves with one status line each. Knowledge that's only in the user's head becomes `TODO:` stubs or a `setup/questionnaire.md`.

## 5. Actions, tools and people
- Beyond reading and writing files, what must the work *do*: send email, update a CRM, schedule, publish?
- Which connectors or MCPs are available? Which models and harnesses will people use?
- For each skill, script or connector: at which step is it needed, why, and does it only read or also write?
- Who else touches this work, and what do they need to find without asking you?
- How will it be shared: local only, Google Drive or OneDrive, a platform?

**Becomes:** a Tools table in each contract that uses one, process steps that name the connector to use, pointer files for each harness, permissions for each folder, and routing rows for each role.

## 6. Risk
- What sensitive data is involved, and where must it stay?
- What untrusted content comes in: web pages, uploads, inbound email, transcripts?
- Which actions can't be undone?
- Who may see or edit which parts?

**Becomes:** the safety plan (see `security.md`), `_inbox/` for untrusted inputs, and a person as the check on every irreversible step.

## Closing the interview
Fill in `assets/templates/brief.md` and read it back to the user. A misunderstanding here costs one minute to fix; after scaffolding it costs an hour.
