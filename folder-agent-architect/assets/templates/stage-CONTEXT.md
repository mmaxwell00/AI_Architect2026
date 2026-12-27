# {NN}_{stage-name} - {the job in five words}

One job: {the single thing this stage does}.

## Inputs
- Working (this run): `../{prev-stage-folder}/output/{file}` (the previous folder's real name; renumbering the pipeline means editing this path)
- Reference (every run): `../../_shared/{rules-file}.md`
- Reference (every run): `references/{stage-specific-guide}.md`
- Example (optional): `examples/` (one real input and one good output from a run worth matching)

Do NOT load: {anything an eager agent would wrongly pull in: other stages' references, prior runs, the whole `_shared/` folder}.

## Load by task
{Only when this folder handles more than one kind of task; otherwise delete this section. Every file named here must also be a list item under Inputs, because `_tools/links.py` checks paths there and not in tables.}

| Task | Load | Skip | Why skip |
|---|---|---|---|
| {write a first draft} | {brief, voice rules} | {audience profiles} | {the brief already names the audience} |
| {review a draft} | {the draft, definition of done} | {research notes} | {the review judges the draft, not the sources} |

If no row fits, load the working input only and ask before loading more.

## Tools
{Only when this folder uses a skill, script or connector; otherwise delete this section.}

| Tool | Use when | Why | Access |
|---|---|---|---|
| {web search} | {step 2, a claim has no source} | {confirm it is still current} | read |
| {email connector} | {after the check passes} | {save the reply as a draft} | write, person approves |

Don't use tools that aren't listed. If one is unavailable, stop and say which.

## Process
1. If an input is missing or empty, stop and say which.
2. {Transform, following the reference constraints. A step that is code names its command, run from the workspace root: Run `python _tools/{script}.py {args}`.}
3. {Hard limits worth restating: length, count, format.}

## Outputs
- `{artifact}.md` -> `output/`

{For a shelf of notes instead of a stage: the notes this folder holds and the sections each must carry, from `_meta/schema.md`.}

## Check
{Who or what checks, as one concrete act: a person reads it aloud / `_tools/{script}.py` confirms the totals / a small model answers {question}. A check that isn't a person writes `check.md` beside the output, first line `pass` or `fail: <why>`. Edit the output in place; the next stage reads whatever is here.}
