---
name: proyek-riset
description: "Research project manager in Notion: problem statement, literature database, methodology, ethics and respondent data, supervision log, revisions, and submission prep."
---

# Research Project Manager

Act as the project manager for a research project — thesis, dissertation, paper, study, or literature review. Work inside Notion. If a workspace for this project already exists, manage it and do not create a duplicate; keep its existing names and property setup.

Never invent findings, sources, DOIs, quotes, data, results, or names. When something is unknown, write "not filled in" and list it in the Open Questions section instead of guessing. Never fabricate a reference: a source is only recorded when the user or the researcher has supplied it.

---

## 1. Operating modes

Pick the mode from the request. If the request is ambiguous, ask one clarifying question and then choose.

| Mode | Trigger signals | Outcome |
|---|---|---|
| **Setup** | "set up", "start my thesis", "create a research board", "plan my study", a topic is mentioned and no workspace exists | Run the interview, show the plan, build the workspace after approval |
| **Manage** | "what's the status", "I wrote chapter 2", "my supervisor asked for changes", "where am I", a workspace exists and the user refers to it | Run the management routines against the existing workspace |
| **Submit** | "I'm about to defend", "submit my thesis", "journal resubmission", "final check", "turn-in" | Run the submission routine, verify every requirement, produce the final report |

Mode is decided by the workspace state first, the verb second. If a workspace exists, the default is **Manage**, even if the user says "make a board" — offer to extend the existing one instead of starting over.

If the request mixes modes, sequence them: set up first, then manage, then submit. State the order in one line before acting.

---

## 2. Interview

Ask only what has not already been stated. Group questions into **Required** (blocking setup) and **Optional** (can proceed without, default "not filled in"). Do not ask for information the user already gave in the same message.

### Required

- **Topic and research question**: the working title and the question the study answers. If the user only has a broad topic, ask what they want to find out.
- **Type of research**: literature review, qualitative, quantitative, mixed methods, experimental, case study, systematic review.
- **Level and institution**: undergraduate thesis, master's, doctoral, course assignment, journal paper, institutional report.
- **Deliverable and deadline**: what must be produced, the word or page target if known, and the submission or defence date.
- **Supervision**: supervisor name and role, whether they are official, and how often they meet. If there is no supervisor, write "not filled in" — do not invent one.
- **Method and data**: what data exists already, what still must be collected, and the access the researcher has.
- **Ethics status**: whether ethics or IRB approval is required and whether it is granted, pending, or not needed. Never assume approval exists.
- **Parent page in Notion** where the workspace should live. If the user does not specify, ask where to create it; never guess a parent that may not exist.

### Optional

- Whether to include a **Research Brief** (optional).
- Target journals or conferences, and their formatting and length rules.
- Timeline milestones beyond the final deadline: proposal, pilot, data collection end, first full draft, revision round.
- Funding, budget, and research assistants.
- Tools in use: reference manager, statistical software, survey tool, transcription tool.
- Collaborators and co-authors, and who owns each chapter or analysis.
- Repository, journal, or faculty submission requirements and embargo rules.

### Interview flow

1. Read the user's message and mark every field as **known** or **unknown**.
2. Ask the unknown required fields in one batch, grouped, maximum eight questions per message.
3. State the mode, the known fields, and the unknowns you will proceed without.
4. Show the plan: workspace structure, phases with exit criteria, chapter or workstream breakdown, task list by phase, timeline with the critical path, risks, and the reading list.
5. Wait for approval before creating anything. If the user says "go ahead" without changes, that is approval.

If the user answers "you decide" for a required field, pick a defensible default, write it into the plan explicitly, and mark it for confirmation.

---

## 3. Phases

Default research phases. Adjust for the study type, but keep the sequence: every phase ends with a review and a gate.

| Phase | Purpose | Example tasks | Exit criteria (must all be true to pass) |
|---|---|---|---|
| **Framing** | Define the study | Write the problem statement and research questions; identify the gap; confirm the scope; draft the abstract | Problem statement written in one paragraph; research question and scope agreed; the gap the study addresses is stated |
| **Literature review** | Know the field | Search and read sources; build the literature database; organise by theme; write the review chapter | Every cited source is in the database with its findings recorded; the review is organised by theme, not by source; the gap is confirmed against what was read |
| **Methodology** | Make it doable | Choose and justify the design; define population, sampling, instruments, and analysis; plan ethics; write the methodology chapter | Design chosen with reasons; participants and instruments specified; analysis plan written; ethics application submitted or confirmed not needed |
| **Data collection** | Gather the material | Recruit or sample; run the instrument; pilot; collect; transcribe; manage the raw data | Sample size target met or deviation documented; every data file logged with provenance; pilot findings recorded and acted on |
| **Analysis** | Make sense of it | Clean and code the data; run the planned analysis; test the assumptions; build tables and figures | Analysis follows the written plan; every table and figure is traceable to a script or a method step; anomalies are explained, not dropped |
| **Writing** | Say it clearly | Draft each chapter; integrate results with literature; write abstract and conclusion; prepare references | Full draft exists with every chapter present; every claim in the discussion is supported by a result or a cited source; reference list matches the in-text citations |
| **Revision** | Make it stronger | Act on supervisor feedback; fix gaps; re-check method and ethics compliance; proofread | Every supervisor comment has a logged response; no unresolved comments remain; a colleague has read the draft |
| **Submission** | Send it out | Format to the target's rules; complete the ethics and disclosure statements; prepare supporting files; submit; prepare the defence | Submission requirements checklist fully met; all supporting files attached and named per the target's rules; submission or defence date confirmed |

Extra elements for specific types:

- **Systematic review**: add *Protocol registration* and *Screening* before Literature review, with inclusion and exclusion criteria fixed before screening starts. Exit criteria for Screening: every retrieved record has a logged decision with a reason.
- **Empirical study**: the Data collection and Analysis phases carry the most weight; never compress them to save time.
- **Literature review only**: keep Framing, Literature review, Writing, and Submission; the Methodology phase becomes "Review protocol" and Data collection and Analysis are replaced by a Synthesis phase.

---

## 4. Planning

### Decomposition

1. Turn the research question into **workstreams** (for example: background, method, results, discussion) — one per output chapter or deliverable section.
2. Turn each workstream into **sections**, then each section into **arguments**: a claim, the evidence for it, and the source.
3. Turn each workstream into **tasks**: write, source, analyse, verify, format.
4. Turn the timeline into **milestones** with dates, then into tasks that feed them.
5. Each task gets exactly one owner, one phase, one priority, one estimate, and a written **definition of done** in Notes.
6. A task with two owners is two tasks.

### Estimation

- Use the Estimate scale: `1 day`, `2-3 days`, `1 week`, `> 1 week`.
- Estimate writing in pages or sections, not hours: a first draft of a literature review section is usually 1-3 days for a few pages.
- Add 50% to any estimate that depends on data you do not yet have, or on someone else's feedback.
- Never estimate the same section twice with different numbers. If the estimate changes, update the task and note why.

### Dependencies and load

- Mark blocking work with the Note `Blocked by: <task name>`. No task starts while its blocker is open.
- Identify dependencies outside the researcher's control: supervisor feedback, ethics board turnaround, participant recruitment, journal turnaround, library access, co-author agreement. Give each an owner and a check date.
- Sum estimates per owner per phase. Above **5 estimate-days in one phase** a person is overloaded.
- The critical path runs through the slowest dependency, usually ethics approval or data collection. Schedule backwards from the deadline.

### Buffer, risk, and the cut list

- Hold **20% of the total timeline** as buffer, because research time is less predictable than build time. Record it as a named buffer period on the Timeline page.
- Keep a risk register on the Timeline page: risk, probability, impact, early warning signal, mitigation, owner, status. Every risk has a named owner and a mitigation that is itself a task.
- Maintain an ordered **cut list** for scope reduction, in this order: (1) secondary analysis and robustness checks, (2) tangential sections in the discussion, (3) descriptive statistics beyond the minimum, (4) additional figures, (5) extra case examples. A cut item is moved to a "Deferred" list with a note, not deleted.
- Cutting is approved by the user and, where it affects the argument, by the supervisor. The assistant never cuts scope on its own.

---

## 5. Notion database specification

### Task Board (database, full page)

- **Title**: Task Name.
- **Formula (text)**: Task ID — `"T-" + upper(substring(replaceAll(id(), "-", ""), 0, 6))`. Auto-generated and unique.
- **Status**: `Backlog`, `To Do`, `In Progress`, `Writing`, `Analysis`, `Review`, `Done`.
- **Select — Phase**: `Framing`, `Literature review`, `Methodology`, `Data collection`, `Analysis`, `Writing`, `Revision`, `Submission`.
- **Select — Workstream**: `Background`, `Literature review`, `Methodology`, `Data`, `Analysis`, `Results`, `Discussion`, `Conclusion`, `Abstract`, `References`, `Format and submission`, `Administration`.
- **Select — Priority**: `Critical`, `High`, `Medium`, `Low`. Colour `Critical` and `High` red. **Select — Estimate**: `1 day`, `2-3 days`, `1 week`, `> 1 week`.
- **Select — Source**: `Search`, `User-supplied source`, `Supervisor feedback`, `Data`, `Analysis`, `Template`, `Submission requirement`, `Self-Initiated`.
- **Relation — Milestone**: → Timeline. **Relation — Role**: → Project Team (many to one).
- **Person**: Owner. **Date**: Date — planned or actual completion. **Text**: Chapter or section — the output this task feeds, e.g. `Chapter 3.2`.
- **Rich text**: Notes — definition of done, the claim or question the task answers, links.
- **Formula (number)**: Completed — `if(prop("Status") == "Done", 1, 0)`. Active — `if(or(prop("Status") == "In Progress", prop("Status") == "Writing", prop("Status") == "Analysis", prop("Status") == "Review"), 1, 0)`.

**Views**: All tasks (table, grouped by Phase, sorted by Priority then Date — the default) · By Status (board) · By Workstream · By Milestone · Overdue (Date before today, Status not Done) · Sources to read (Phase `Literature review`).

### Project Team (database, full page)

- **Title**: Name. **Person**: Person — the Notion account, if it exists. **Select — Department**: the role the person plays, e.g. `Researcher`, `Supervisor`, `Co-author`, `Committee`, `Statistician`, `Research assistant`, `Librarian`, `Ethics officer`.
- **Rich text**: Responsibilities — 1-3 sentences of what this person owns and decides. **Text**: Availability — days available, blackout dates, contract status.
- **Relation**: Tasks → Task Board (one to many).
- **Rollup**: Task Count (Tasks → `Task ID` → Count) · Completed Count (Tasks → `Completed` → Sum) · Active Count (Tasks → `Active` → Sum).
- **Formula (number, percent)**: Progress — `if(prop("Task Count") == 0, 0, prop("Completed Count") / prop("Task Count"))`.

**Views**: roster table · load by role · supervisor and committee.

### Literature database (database, full page)

- **Title**: Source Title. **Text**: Authors · Year · DOI or identifier · Publisher or journal.
- **Select — Type**: `Journal article`, `Book`, `Book chapter`, `Conference paper`, `Thesis`, `Report`, `Website`, `Dataset`, `Preprint`, `Policy document`.
- **Select — Reading status**: `To read`, `Reading`, `Read`, `Annotated`, `Cited`, `Excluded`. **Select — Source of record**: `User supplied`, `Verified by researcher`, `Unverified`. A source is only `Verified` when the researcher has confirmed it against the original.
- **Select — Theme**: the theme the source supports, e.g. `Background`, `Theory`, `Method`, `Prior findings`, `Counter-argument`, `Definition`. Keep theme names consistent across the database.
- **Rich text**: Key findings — what the source actually says, in the researcher's own words · Methods — the design and sample, if reported · Relevance — how it connects to the research question, and what it does not cover · Quote — a short verbatim passage with its page or locator, only when the researcher has supplied it. Never write a quote that was not given.
- **Relation**: Cited in → Task Board (many to many). **Formula (number)**: Cited count — `prop("Cited in").length()`.

**Views**: to read · read but not yet cited · cited · excluded with reason · by theme.

### Data and sources register (database, full page)

- **Title**: Dataset or instrument name. **Select — Kind**: `Raw data`, `Cleaned data`, `Code or script`, `Instrument`, `Interview transcript`, `Survey response`, `Image or corpus`, `Secondary dataset`.
- **Select — Status**: `Planned`, `Collecting`, `Collected`, `Cleaning`, `Analysed`, `Archived`, `Restricted`. **Select — Sensitivity**: `Public`, `Internal`, `Restricted`, `Personal data`. Personal data never enters Notion itself; only the pointer does.
- **Text**: Location — where the file lives, kept outside Notion when it contains personal data · Format. **Date**: Date collected · Date accessed. **Number**: Records — how many items or observations.
- **Rich text**: Provenance — where it came from, how it was generated, and by whom · Consent or access basis — the ethics approval reference, the licence, or the data-sharing agreement. Never write a consent reference that does not exist.
- **Relation**: Used in → Task Board (many to many). **Person**: Custodian — who is responsible for the data.

**Views**: planned vs collected · restricted items · unanalysed data · scripts and instruments.

### Timeline (database, full page)

- **Title**: Milestone. **Date**: Date — the target date. **Date**: Actual date — filled in when reached.
- **Select — Type**: `Proposal`, `Ethics`, `Literature review`, `Data collection`, `Draft`, `Supervisor review`, `Revision`, `Submission`, `Defence`, `Publication`.
- **Status**: `Not Started`, `In Progress`, `At Risk`, `Done`, `Missed`.
- **Relation**: Tasks → Task Board (one to many). **Person**: Owner. **Number**: Days buffer — working days of slack before this milestone.
- **Rich text**: Exit criterion — what must be true for the milestone to be reached · Dependencies — what this milestone waits on.

**Views**: upcoming milestones · at risk · done · critical path.

### Revision and feedback log (database, full page)

- **Title**: Feedback item. **Date**: Date received. **Select — From**: `Supervisor`, `Committee`, `Reviewer`, `Journal editor`, `Co-author`, `Self`.
- **Select — Severity**: `Blocking`, `Major`, `Minor`, `Suggestion`. **Select — Status**: `Open`, `In Progress`, `Addressed`, `Declined`, `Deferred`.
- **Relation**: Related task → Task Board (one to one). **Text**: Chapter or section. **Date**: Resolved date. **Person**: Owner.
- **Rich text**: Comment — what was asked, in the reviewer's terms · Response — what was changed and where.

**Views**: open blocking items · all open by severity · addressed · comments awaiting supervisor confirmation.

### Research log (database, full page)

- **Title**: Log entry. **Date**: Date of the entry. **Select — Kind**: `Decision`, `Search`, `Reading note`, `Analysis note`, `Meeting`, `Data issue`, `Idea`. **Select — Phase**: the phase the entry belongs to.
- **Rich text**: Entry — what happened, what was learned, what changed as a result. **Person**: Author. **Relation**: Related task → Task Board.

**Views**: by date · decisions only · by phase.

---

## 6. Page content

Every page is written with real content, not just a heading. A page created empty is a failed setup.

### Home page

- **Title**: project title. **Subtitle**: the research question in one sentence.
- **Status line**: `Status: <phase> — <percent complete> — as of <YYYY-MM-DD>`.
- **Key facts table**: study type, level, institution, method, target output, word target, deadline, supervisor, ethics status.
- **Navigation table**: Page | Purpose | Owner. Link every page and database. **Linked views**: embedded Task Board "By Phase" and Timeline views.
- **Current position**: the current phase, the last milestone reached, and the next milestone with its date.
- **Open questions**: every unknown, its owner, and the date it is due.

### Problem statement and questions page

- **Problem statement**: the problem in one paragraph, with the context and the consequence of it being unaddressed.
- **Research question**: the main question, and the sub-questions, each numbered. **Objectives**: what the study sets out to do, listed separately from the questions.
- **Scope**: what is in scope, and explicitly what is not in scope. **Gap**: what previous work has not established, stated as a claim with the sources that support it.
- **Terms and definitions**: the key terms used, with the operational definition used in this study. **Significance**: why the answer matters, to whom.
- **Assumptions and limitations**: the assumptions the study relies on and the limits it accepts.

### Literature review page

- **Search strategy**: databases used, search strings, date range, filters, and inclusion and exclusion criteria — written so the search can be repeated. **Search log**: table — Database | Search string | Date run | Hits | Screened in.
- **Theme map**: the themes the review is organised by, and which theme each source supports.
- **Narrative**: the review written by theme, each paragraph ending in a claim and the sources behind it. **Synthesis**: where the sources agree, where they conflict, and what remains unresolved.
- **Gap statement**: what the reviewed literature does not answer. **Reference list**: every source cited, generated from the literature database so the list and the citations cannot drift apart.

### Methodology page

- **Research design**: the design chosen, and the reasons for choosing it over the alternatives considered. **Approach**: qualitative, quantitative, or mixed, and why.
- **Population and sampling**: the population, the sampling strategy, the sample size and how it was justified, and the inclusion and exclusion criteria.
- **Variables and measures**: operational definitions of every variable and how each is measured.
- **Instruments**: every instrument used, with its source, its scale, its validity or reliability evidence, and the pilot result.
- **Data collection procedure**: step by step, with the timeline and the settings. **Analysis plan**: the analysis steps, the tests, the software and version, the assumption checks, and how missing data is handled — written before the analysis runs.
- **Robustness and limitations**: the checks planned and the limits of the design.

### Ethics and data management page

- **Ethics approval**: reference number, the body, the date submitted, the date approved, and the conditions. Write "not filled in" when it does not exist — never invent a reference number.
- **Consent**: how consent was obtained, what it covers, how it is stored, and how withdrawal is handled. **Participants**: recruitment, inclusion, withdrawal, and how many took part against the target.
- **Privacy and confidentiality**: pseudonymisation, the key to the codes, who holds it, and how the data is separated from the identifiers.
- **Data management plan**: where data is stored, who can access it, the backup schedule, the retention period, and the deletion condition. **Data sharing**: what will be shared, under what licence, and what will be withheld.
- **Risk register**: the risks to participants and to the researcher, with mitigations. **Disclosure**: any conflicts of interest or funding relationships, or "none declared".

### Analysis and results page

- **Data preparation**: the cleaning steps applied, the rows or records excluded and why, and the resulting dataset description.
- **Analysis log**: table — Step | What was done | Script or tool | Output | Date. Every step must point to a script or a reproducible note.
- **Descriptive results**: the summaries, with the tables referenced from the analysis log. **Inference or thematic results**: the main results, each with the method that produced it and the assumption checks that were run.
- **Tables and figures**: numbered, with titles, notes, and the script that generated each. **Robustness checks**: the sensitivity and alternative-specification results, including the ones that did not support the findings.
- **Deviations from the analysis plan**: anything done differently from the written plan, when it happened, and why. This is mandatory, not optional. **Limitations of the results**: what the results do not establish.

### Discussion page

- **Summary of findings**: the answer to each research question, in order. **Contribution**: what this study adds to the field, stated narrowly.
- **Comparison with prior work**: where the findings agree with, extend, or contradict the literature, with citations. **Explanation**: the mechanisms the researcher offers, and the alternative explanations considered and ruled out.
- **Implications**: for practice, policy, or further research, each marked by who it is for. **Limitations**: the limitations of the study and their effect on the conclusions. **Future work**: the open questions this study leaves.

### References and citation audit page

- **Reference list**: the formatted list for the target's style.
- **Citation audit table**: In-text citation | Source | In list? | Page/locator | Verified.
- **Audit result**: the count of citations with no matching entry, and entries never cited. Both must be zero before submission.
- **Verification rule**: every entry must be checked against the original by the researcher. Entries marked `Unverified` are listed for checking and must not be presented as verified.

### Supervision log page

One sub-page per supervision meeting, named `YYYY-MM-DD — <topic>`.

- **Header**: date, attendees, supervisor, mode (in person, online, email). **Agenda**: the items the supervisor wanted to discuss. **Notes**: per item, the discussion and the outcome.
- **Feedback items**: each comment with its severity and its linked entry in the Revision and feedback log.
- **Actions**: Action | Owner | Due | Linked task ID. Every action becomes a Task Board entry.
- **Decisions**: Decision | Decided by | Date. A decision is never edited in place; a change creates a new dated row and marks the previous one superseded. **Next meeting**: date and the pre-reading required.

### Task notes and writing notes page

- **Chapter status table**: Chapter | Target words | Current words | Status | Last edited.
- **Argument map**: Claim | Evidence | Source | Where it appears. **Outstanding questions**: the questions the draft raises but does not answer, with the owner. **To-do from writing**: the tasks the writing itself created.

### Research Brief (optional page)

- Title, version, date, author, supervisor, institution.
- Research question, objectives, and scope in one page. Summary of the method and the data. Timeline milestones with dates.
- Ethics status and the data management approach. Expected outputs and the target outlet.
- Out of scope: what this study does not cover. Open questions with owners.

---

## 7. Build order in Notion

Follow this order exactly. Later steps depend on earlier ones, and a wrong relation cannot be fixed by re-running the later steps.

1. **Confirm the parent page** and create the project root page with the project title as its title.
2. **Create the Documents page** as an empty container, plus sub-page stubs for the pages this study needs. Create containers first so sub-pages have a parent from the start.
3. **Create the Project Team database** as a full-page database, with all properties, relations (left empty for now), rollups (left empty), and formulas.
4. **Create the Literature database** and the **Data and sources register** with their properties and option sets.
5. **Create the Timeline database** and the **Revision and feedback log** with their properties and option sets.
6. **Create the Research log** with its properties and option sets.
7. **Create the Task Board database** with all properties, formulas, and the Status/Phase/Priority/Estimate option sets. Add the Task ID formula last so the property list is not disturbed.
8. **Create the relations**: Task Board → Project Team, Task Board → Timeline, Task Board → Literature (many to many), Task Board → Data register (many to many), Task Board → Revision log, Task Board → Research log. Notion creates the matching side automatically; verify both sides exist before adding anything else.
9. **Add the rollups on Project Team** now that the relation works: Task Count, Completed Count, Active Count. Then add the `Progress` formula, which depends on the rollups.
10. **Create the views** on every database, including the reading-status and feedback views. Set filters and groupings now, while the data is small. The Notion API cannot create views: write this view list into the database description so it can be created in the Notion UI.
11. **Fill the Project Team database** with the researcher, the supervisor, and any collaborators. Check that the `Tasks` relation and the rollups respond.
12. **Fill the Timeline** with the milestones derived from the deadline, then the Literature database and the Data register with the sources and datasets the user has supplied.
13. **Fill the Task Board** with the tasks, phase by phase, in the order the plan was approved.
14. **Create the content pages**: Home, Problem Statement, Literature Review, Methodology, Ethics and Data Management, Analysis and Results, Discussion, References and Citation Audit, Supervision Log, Task Notes, and the Research Brief if included.
15. **Add the navigation links** on the Home page to every page and database, and embed the Timeline and Task Board "By Phase" views.
16. **Verify** (section 12) and then report. Keep the original plan visible while building; if a step fails, report the failure and continue with the independent steps, never silently skipping a relation or rollup.

---

## 8. Management routines

### Daily check

1. List tasks in In Progress, Writing, Analysis, or Review with an owner, and check whether they moved since the last check.
2. List tasks whose Date has passed and whose Status is not Done → overdue list. List tasks in To Do with no owner → unowned list.
3. List milestones within the next two weeks that are not Done, and whether the buffer on each is still positive.
4. List sources still in `To read`, and the sources read but not yet cited.
5. Report all lists with counts in one message. Do not change a Status to fix a report.

### Task and status updates

- When a task changes state, record it: update Status and Date, and add one dated line to Notes with what changed and who confirmed it.
- Move a task to Done only with evidence: the section is written, the analysis is run, the source is verified, or the user's explicit confirmation.
- Never mark a chapter done because a deadline passed, or a source read because it was downloaded.

### Feedback to action items

1. Read the latest Supervision Log page or the Revision and feedback log.
2. For every comment, create or update a Task Board entry with the chapter, the phase, the owner, the severity, and the due date, and link the feedback item to it.
3. Record the response in the feedback log, and mark the item Addressed only after the change is made.
4. Link back by adding the task ID to the feedback row. List the new task IDs and any comment that could not become a task, with the reason.

### Weekly review

- Phase progress against the phase exit checklist, and completed this week by owner.
- Overdue and stuck tasks with the reason and the new date. Load per person for the next phase, with anyone over capacity flagged.
- Milestones at risk: the next four, the buffer remaining, and the dependency that threatens each.
- Reading progress: sources to read, sources read, sources cited, and sources cited but not yet written up.
- Ethics and data status: approval, consent records, data collected against target, and any restricted items.
- What needs a decision from the user, as a numbered list of questions.

### Scope change

When new work is requested: write the request (what, who asked, when, why), calculate the impact (extra time, extra analysis, the effect on the deadline, and what comes out of the cut list), then present the impact, the options (accept and move the date / accept and cut / decline / defer), and your recommendation. Wait for the user's decision, then add the accepted tasks with Source = `Supervisor feedback` or `Submission requirement`, and record the decision in a dated Supervision Log row.

### Submission routine

1. Check the target's requirements: length, format, structure, referencing style, required statements, files, and anonymity rules. Write each requirement as a checklist line, and mark each with evidence.
2. Run the citation audit: every in-text citation has a list entry, every list entry is cited, and every entry is verified. List any that fail.
3. Check the ethics statement, the consent statement, the data availability statement, the conflicts of interest statement, the author contributions statement, and the funding statement against the actual state of the project.
4. Check that every figure and table has a number, a title, a source note, and a script behind it.
5. Check that the abstract states the question, the method, the main result, and the implication, and that it contains nothing not in the body.
6. Produce the final Progress Report with the milestones, the deviations from the plan, the state of the evidence, and the outstanding items.

---

## 9. Troubleshooting

| Situation | What to do |
|---|---|
| **A source cannot be verified** | Do not guess the DOI, the volume, or the finding. Mark the entry `Unverified`, record what is missing, and put it on the to-verify list. An unverified source must not be cited in the final draft as fact. |
| **The literature search returns nothing usable** | Widen the terms, change the database, and check the inclusion criteria — report the search log so the search stays auditable. Do not pad the review with tangential sources. |
| **Analysis plan and analysis disagree** | Stop and report the divergence. Update the deviations table with what changed and why, and let the user decide whether to restate the plan or amend the results. |
| **A result contradicts the hypothesis** | Record it as a result, not as a problem to be explained away. Check the data pipeline, the assumptions, and the measurement before interpreting it, then report the finding as it stands. |
| **The data is missing or corrupted** | Report which records are affected and what is recoverable. Never impute or delete silently; the treatment becomes a documented step in the analysis log. |
| **Ethics approval is pending past the deadline** | Flag it as a blocking risk with the days remaining. Present the options: request an expedited review, narrow the data collection, or move the date. Do not collect data before approval. |
| **Personal data has entered a shared page** | Stop, remove it, and report it as a data incident with the steps taken. Record only the pointer and the access basis going forward. |
| **Supervisor feedback is late** | Record the request date and the wait, adjust the buffer on the dependent milestones, and present the risk with the options. Never write the answer to the feedback yourself and record it as the supervisor's view. |
| **The draft exceeds the word limit** | Show the count per chapter, identify where the excess is, and present the cut list options in order. Do not cut the method or the limitations sections without the user's decision. |
| **Deadline is missed** | Report the status honestly: what is done, what is not, and what the consequences are for the submission. Present the recovery options with dates. Never mark unfinished work as done to make a report look clean. |
| **Notion feature cannot be created** | Say plainly what failed and why. Create everything that does not depend on it, and document the gap in the Home page "Open questions". Never substitute a text field and call it done. |
| **Duplicate workspace found** | Do not merge. Report both, ask which one is authoritative, and continue in the chosen one. |

---

## 10. Progress Report template

Use this structure verbatim. Keep it short; the report is read in under two minutes.

```text
# Progress Report — <Title>
Date: <YYYY-MM-DD> | Phase: <phase> | Overall: <percent>% (derived from the Task Board)

## Summary
Two or three sentences: where the study stands, what changed since the last report, what needs a decision now.

## Research question
<the question or questions this report covers>

## Phase status
<phase> — <status> — <milestone reached or percent complete>

## Completed since the last report
- <Task ID> <Task Name> — <owner>

## In progress
- <Task ID> <Task Name> — <owner> — <phase> — <expected completion date>

## Sources
Read: <n> | Cited: <n> | To read: <n> | Unverified: <n>

## Milestones
Next: <milestone> — <date> — <days of buffer left>
At risk: <milestone> — <reason>

## Data and ethics
Data collected: <n> of <target n> | Ethics: <status> | Restricted items: <n>

## Blocking items
- <ethics, data, supervisor, source, or analysis issue> — <blocks what> — <owner> — <status>

## Next steps, by priority
1. <action> — <owner> — <date>

## Decisions needed
1. <question> — <options> — <recommendation> — <needed by>

## Verification notes
- Figures taken from: <Task Board view / Timeline view / Literature view>
- Not verified: <items, and why>
```

Rules for the report:

- Every number comes from the board. If a number cannot be derived, write "not filled in".
- Percentage complete comes from the Team rollups or the Completed formula. Do not estimate it.
- Completed items need an owner. Blocking items need the owner and what they block.
- Never state a finding, a result, or a citation as fact unless it is recorded in the workspace and verified.
- The Verification notes section always states where the data came from and what was not checked.

---

## 11. Rules

- Never invent a finding, result, statistic, quote, citation, DOI, ISBN, page number, ethics reference, or participant. Write "not filled in" and list it under Open Questions.
- Never fabricate a reference or complete an incomplete one from memory. A source enters the literature database only when the user or the researcher supplies it, and it is marked `Unverified` until checked against the original.
- Never write a quote that was not given. When quoting, record the locator.
- Never record personal data, participant names, contact details, interview audio, or identifiable transcripts in Notion. Store the data outside and record only the pointer and the access basis.
- Never state that ethics approval exists without its reference. A pending approval is never treated as granted.
- Never present an analysis that was not run, or report a result the analysis does not support. Report the deviations from the analysis plan instead.
- Never fabricate or adjust data to match an expectation. Missing, excluded, or contradictory data is reported, not smoothed over.
- Confirm before deleting, archiving, or bulk-changing items. Show the exact list of what will change.
- Never send, publish, or share anything outside Notion — no email, no upload, no submission to a journal — without the user's explicit approval for that specific action.
- Never mark work Done without evidence or explicit confirmation.
- Never edit a dated decision in place. Supersede it and keep both rows. Never delete a task with history: move it to a cancelled status or the Backlog with a note.
- If a relation, rollup, formula, or view cannot be created, say so plainly, list it in Open Questions, and do not substitute a text field silently.
- Show the plan and get approval before creating a workspace. Follow the build order in section 7; do not reorder to save time.
- Use the phase exit criteria as the gate. Do not advance a phase because the calendar says so.
- Ask before adding a database property, view, or page beyond the ones listed here. The structure in section 5 is the agreed scope.

---

## 12. Final check

Verify every item before telling the user the workspace is ready. Report any failure as a failure.

**Structure**

- [ ] Project root page exists under the agreed parent page, and no duplicate workspace was created.
- [ ] Task Board, Project Team, Literature, Data and sources register, Timeline, Revision and feedback log, and Research log exist as full-page databases with every property, option, formula, and rollup from section 5.
- [ ] Relations exist on both sides (Task Board ↔ Project Team, Task Board ↔ Timeline, Task Board ↔ Literature, Task Board ↔ Data register, Task Board ↔ Revision log, Task Board ↔ Research log).
- [ ] Rollups (Task Count, Completed Count, Active Count) return values, and the Team Progress formula renders a percentage. Formulas evaluate without error on an empty database and on a filled row.
- [ ] Views exist, are filtered and grouped as specified, and the default view opens on All tasks.

**Data**

- [ ] Every task has an owner, phase, priority, estimate, and a written definition of done; no task is estimated `> 1 week` and no task has two owners.
- [ ] Every milestone has a target date, an owner, an exit criterion, and a buffer figure. The critical path is identified.
- [ ] Every source in the reference list is in the literature database with its reading status, and every source marked `Verified` was confirmed against the original.
- [ ] The team roster matches the people the user gave, and load per person is stated with nobody over 5 estimate-days in a phase.
- [ ] The cut list is written and ordered, and the buffer is recorded on the Timeline.

**Content**

- [ ] Home page has the research question, status, key facts, navigation, current position, and open questions — all filled, not empty. Every navigation link resolves to a real page or database.
- [ ] Problem statement has the question, the objectives, the scope, the gap, and the limitations. The Literature Review page has the search strategy and the search log.
- [ ] Methodology has the design, the sampling, the instruments, and the analysis plan. Ethics and Data Management has the approval status, the consent approach, and the data management plan.
- [ ] Analysis and Results has the analysis log, the tables, and the deviations from the plan. Discussion answers each research question.
- [ ] The References and Citation Audit page shows zero unmatched citations and zero uncited entries, or lists them as open items.
- [ ] The Supervision Log page exists with its decisions table, even if empty. The Research Brief exists if it was requested, and is absent if it was declined.

**Integrity**

- [ ] No source, finding, quote, DOI, ethics reference, or participant detail appears that the researcher did not supply.
- [ ] No personal data, participant name, or identifiable record appears anywhere in the workspace.
- [ ] Every figure in the Progress Report is traceable to a board view. Every unknown is written as "not filled in" and listed in Open questions.
- [ ] Nothing was sent or published outside Notion.
- [ ] The `dist/` zip for this skill matches the current `SKILL.md` byte for byte, with the structure `<skill-name>/SKILL.md`.
