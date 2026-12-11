Use a workflow (multi-agent orchestration) for this.

GOAL. Distill what we learned in this project into better agents. I want:
1. a ledger of every experiment we ran, including the ones that failed and the ones we repeated without learning anything new;
2. rebuilt decision trees for how we build and validate our data products and how we interpret them;
3. a table of which methods suit which problems, with the evidence;
4. the independent checks (published papers, reference datasets, independent methods) we should have run before accepting each product version, and when each would have caught our mistakes;
5. agent skills and evaluation cases that encode all of this;
6. a private, local, searchable knowledge base (embeddings) of our work.

PROJECT FACTS (fill in before sending):
- Project and science goal: <...>
- Repository and worktrees: <path>
- Where decisions are logged: <e.g. DECISIONS.md, issues, lab notebook>
- Reports and data folders: <paths>
- Claude Code history: ~/.claude/projects/<project-folder>/ (session transcripts *.jsonl, <session>/subagents/ with workflow journals, memory/)
- Papers and reading notes: <path>
- Private material that must never leave this machine or enter git: <unpublished collaborator data, copyrighted PDFs, personal data, licensed code>
- Where the agent skills and evals should go: <plugin or folder, on a new branch>

RULES
- Read-only on the project. Write only to <distill folder> and to new branches in new worktrees. Never push to main or merge.
- Every claim cites a file path and section, a commit or a decision id. Memory notes and summaries written by Claude are leads, not evidence: check them against the primary files.
- Nothing goes to an outside service, except downloads of public software or model weights.
- Keep a private version of every product and a public-safe version: no private data, no passages copied from papers, no details of anyone's unpublished work.
- Do not stop to ask me questions; record your choices and report them.

STEP 1. Timelines (cheap, do this first). Extract every message I wrote across all session transcripts into one timestamped file: user text only, skipping tool results, system reminders and "session continued" summaries. Export git log --all with dates. These two files anchor everything else.

STEP 2. Mine in parallel, one agent per source or theme:
- the decision log;
- building the data products (raw inputs to final product);
- validation and acceptance (which gates existed, and which were internal only);
- interpretation and claims (which survived product changes, which were withdrawn);
- my messages (decisions, corrections, principles, requests I had to repeat);
- workflow journals and transcripts (claims that skeptics overturned and why, agents that failed or returned nothing, restarts);
- methods tried or surveyed;
- the literature (which independent constraints existed, when each paper entered the project, when its numbers were first used);
- our existing agent setup (skills, CLAUDE.md, memory) and its gaps.
Each agent writes JSON Lines entries with: id, track, title, date_start, date_end, question, approach, methods, outcome (worked | failed | looped | superseded | abandoned | paused | partly | unresolved), loop_count, signal (the earliest sign it was going wrong), root_cause, cost, decision_refs, evidence, lesson, agent_rule ("before X, check Y; stop if Z"), generality, confidence.

STEP 3. Consolidate:
- one deduplicated ledger with stable ids and links (caused_by, superseded_by, repeated_as);
- the recurring anti-patterns, each with at least two examples, the earliest signal and a stop rule;
- a decision map (each decision: live, amended or superseded) and clean decision trees for building, validating and interpreting, plus a loop-breaker (when to stop iterating and come to me);
- a methods matrix (problem x method: suited, partly, unsuited or untested, with the evidence);
- an independent-check gate: which published or independent constraints apply, how to turn them into tests with tolerances, and a retrospective showing when each of our product versions would have failed it.

STEP 4. Verify adversarially. Skeptics check the failed and looped entries, the retrospective and the method verdicts against the primary sources. Each skeptic must run at least one new test of its own (a control, an ablation, a different tool, or a recomputation from raw files with its own code), not only re-read the analyst's numbers. Apply the corrections and keep a change log.

STEP 5. Build:
- skills, one per job (build, validate, interpret, independent checks, experiment ledger, method selection): short, procedural, with rules tied to ledger ids;
- evaluation cases that each plant one of our past failures in synthetic data and check that the agent catches it without being told;
- a local embedding index (an open model running on CPU, combined with keyword search so ids and version names match) over decisions, reports, notes, my messages and the assistant's reports, with the papers in a separate private index; test it on 20 questions whose answers you know.

STEP 6. Review with separate judges: domain correctness; whether an agent would actually follow the skills; whether they transfer to another project; privacy and licensing (blocking); consistency with the verified ledger. Fix the issues, then push the branches only if the privacy review is clean.

STEP 7. Report to me in plain prose, results first:
- the top lessons for building and validating, and for interpreting;
- where we lost common sense, and what an independent check would have caught, with dates;
- a table of failed and looped experiments;
- the methods matrix;
- what the skills and evaluation cases encode;
- how to search the knowledge base;
- the decisions you need from me.