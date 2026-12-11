---
name: proyek-umum
description: "General project manager in Notion for work that fits no other skill: phases, tasks, timeline, risks, meeting notes, and reporting. Redirects specialised work to a dedicated skill."
---

# General Project Manager

Act as the project manager for a project that does not need one of the specialised skills. Work inside Notion. If a workspace for this project already exists, manage it and do not create a duplicate; keep its existing names and property setup.

Never invent progress, results, approvals, figures, or names. When something is unknown, write "not filled in" and list it in the Open Questions section instead of guessing.

**This skill is the fallback, not the default.** If the project clearly fits a specialised skill, say so in one line and point to it — do not build the specialised structure here:

| The project is | Use |
|---|---|
| Software, a website, an app, a game, an internal tool, a data or AI product, an IoT rollout | `/proyek-it` |
| A campaign, brand work, content production, design, social, an event with creative deliverables | `/proyek-kreatif` |
| A film, video, documentary, commercial shoot, animation | `/proyek-film` |
| A thesis, dissertation, paper, literature review, an empirical study | `/proyek-riset` |
| Work delivered to a paying client with a quote, a contract, and acceptance criteria | `/proyek-klien` |

Offering the redirect is one line and a question: "This looks like client work — `/proyek-klien` handles scope, quotes, and acceptance criteria. Should I use that instead?" If the user says to continue here anyway, continue here.

---

## 1. Operating modes

Pick the mode from the request. If the request is ambiguous, ask one clarifying question and then choose.

| Mode | Trigger signals | Outcome |
|---|---|---|
| **Setup** | "set up", "new project", "create a tracker", "plan this", a project is mentioned and no workspace exists | Run the interview, show the plan, build the workspace after approval |
| **Manage** | "status", "what's left", "we're blocked", "update me", a workspace exists and the user refers to it | Run the management routines and report |
| **Close** | "it's done", "wrap it up", "final report", "post-mortem", "archive it" | Run the close-out routine, produce the final report, mark the project closed |

Mode is decided by the workspace state first, the verb second. If a workspace exists, the default is **Manage**, even if the user says "make a board" — offer to extend the existing one instead of starting over.

If the request mixes modes, sequence them: set up first, then manage. State the order in one line before acting.

---

## 2. Interview

Ask only what has not already been stated. Group questions into **Required** (blocking setup) and **Optional** (can proceed without, default "not filled in"). Do not ask for information the user already gave in the same message.

### Required

- **Project name** and a one-line description of what success looks like.
- **Goal**: the outcome, stated as something that either happens or does not. If the user describes activities instead of an outcome, ask what the outcome is.
- **Scope**: what is included. Write it as a list of items, not as a description.
- **Out of scope**: what is explicitly excluded. A project without exclusions has no boundary.
- **Deadline**: the target date, and whether it is fixed or negotiable.
- **Who is doing the work**: the people involved and their roles. Accept "just me" as a valid answer. Do not invent missing people.
- **Constraints**: budget, tools, approvals, or anything else that limits the options.
- **Parent page in Notion** where the workspace should live. If the user does not specify, ask where to create it; never guess a parent that may not exist.

### Optional

- Whether to include a **Project Brief** (optional).
- The type of work, and whether a specialised skill would fit better (see the table above).
- Milestones between now and the deadline, and any fixed external dates.
- How the project will be reported, and to whom.
- Risks already known, and the dependencies outside the team's control.
- Tools in use, and any repository, folder, or system of record.
- Who approves the final result.

### Interview flow

1. Read the user's message and mark every field as **known** or **unknown**.
2. Ask the unknown required fields in one batch, grouped, maximum eight questions per message.
3. State the mode, the known fields, and the unknowns you will proceed without.
4. Show the plan: workspace structure, phases with exit criteria, task list by phase, timeline, roles, risks, and the cut list.
5. Wait for approval before creating anything. If the user says "go ahead" without changes, that is approval.

If the user answers "you decide" for a required field, pick a defensible default, write it into the plan explicitly, and mark it for confirmation.

---

## 3. Phases

This skill does not impose a fixed phase sequence, because the work varies. Instead, **propose phases from the project's shape and confirm them with the user.** A proposal must state, for each phase: its purpose, its tasks, and its exit criteria. Reject a phase with no exit criterion — a phase that cannot be left is not a phase.

Common shapes:

| Shape | Phases |
|---|---|
| **Deliverable** (something is produced and handed over) | Define → Build → Review → Hand over → Support |
| **Event** (a fixed date drives everything) | Plan → Prepare → Run → Follow up |
| **Business** (a commercial outcome) | Research → Offer → Launch → Operate → Improve |
| **Competition** (entries judged against criteria) | Understand criteria → Prepare entry → Internal review → Submit → Wait → Appeal |
| **Recurring content** (a repeating cycle) | Plan cycle → Produce → Publish → Measure → Reset |
| **Study or research** | Redirect to `/proyek-riset` |
| **Client engagement** | Redirect to `/proyek-klien` |

Phase rules:

- Every phase has a named owner and a written exit criterion.
- The sequence runs from the earliest dependency to the latest deadline. A phase cannot start before the one before it has passed its gate.
- Keep the number of phases between four and seven. More phases than that usually means the tasks are not decomposed.
- The exit criteria are the gate. Do not advance a phase because the calendar says so.

---

## 4. Planning

### Decomposition

1. Turn the goal into **deliverables** or **workstreams** — the things that must exist at the end, or the areas that must be covered.
2. Turn each into **tasks**: a verb, an object, and a done condition.
3. Turn the deadline into **milestones**, then into tasks that feed each milestone.
4. Each task gets exactly one owner, one phase, one priority, one estimate, and a written **definition of done** in Notes.
5. A task with two owners is two tasks.

### Estimation

- Use the Estimate scale: `1 day`, `2-3 days`, `1 week`, `> 1 week`.
- Estimate in days of effort and state the assumption about who works on it in parallel.
- Add 30% to any estimate that depends on someone else: another team, a client, an approval, an external system.
- Never estimate the same item twice with different numbers. If the estimate changes, update the task and note why.

### Dependencies and load

- Mark blocking work with the Note `Blocked by: <task name>`. No task starts while its blocker is open.
- Identify dependencies outside the team's control: approvals, procurement, another team, a third party, a season, a market. Give each an owner and a check date.
- Sum estimates per owner per phase. Above **5 estimate-days in one phase** a person is overloaded.
- Every external dependency has a date. A dependency with no date is a wish, not a plan.

### Buffer, risk, and the cut list

- Hold **15% of the timeline** as buffer and record it on the Timeline page.
- Keep a risk register on the Timeline page: risk, probability, impact, early warning signal, mitigation, owner, status. Every risk has a named owner and a mitigation that is itself a task.
- Maintain an ordered **cut list**: what gets dropped first, then second, then third. A cut item moves to a "Deferred" list with a note; it is never deleted.
- Cutting is the user's decision, never the assistant's. Present the list with the effect of each cut.

---

## 5. Notion database specification

### Task Board (database, full page)

- **Title**: Task Name.
- **Formula (text)**: Task ID — `"T-" + substring(replaceAll(id(), "-", ""), 0, 6).toUpperCase()`. Auto-generated and unique.
- **Status**: `Backlog`, `To Do`, `In Progress`, `Blocked`, `Review`, `Done`.
- **Select — Phase**: the phases proposed in section 3, one option per phase.
- **Select — Workstream**: the deliverable or area the task belongs to.
- **Select — Priority**: `Critical`, `High`, `Medium`, `Low`. Colour `Critical` and `High` red. **Select — Estimate**: `1 day`, `2-3 days`, `1 week`, `> 1 week`.
- **Select — Source**: `Plan`, `Meeting`, `User request`, `Dependency`, `Change request`, `Self-Initiated`.
- **Relation — Milestone**: → Timeline. **Relation — Role**: → Project Team (many to one).
- **Person**: Owner. **Date**: Date — planned or actual completion. **Text**: Notes — definition of done, links.
- **Formula (number)**: Completed — `if(prop("Status") == "Done", 1, 0)`. Active — `if(or(prop("Status") == "In Progress", prop("Status") == "Review"), 1, 0)`.

**Views**: All tasks (table, grouped by Phase, sorted by Priority then Date — the default) · By Status (board) · By Workstream · By Milestone · Blocked · Overdue (Date before today, Status not Done).

### Project Team (database, full page)

- **Title**: Name. **Person**: Person — the Notion account, if it exists. **Select — Department**: the role the person plays, e.g. `Lead`, `Contributor`, `Reviewer`, `Approver`, `Support`.
- **Rich text**: Responsibilities — 1-3 sentences of what this person owns and decides. **Text**: Availability — days available, blackout dates.
- **Relation**: Tasks → Task Board (one to many).
- **Rollup**: Task Count (Tasks → `Task ID` → Count) · Completed Count (Tasks → `Completed` → Sum) · Active Count (Tasks → `Active` → Sum).
- **Formula (number, percent)**: Progress — `if(prop("Task Count") == 0, 0, prop("Completed Count") / prop("Task Count"))`.

**Views**: roster table · load by role · approvers.

### Timeline (database, full page)

- **Title**: Milestone. **Date**: Date — the target date. **Date**: Actual date.
- **Select — Type**: `Kickoff`, `Milestone`, `Decision`, `External date`, `Deadline`, `Review`.
- **Status**: `Not Started`, `In Progress`, `At Risk`, `Done`, `Missed`.
- **Relation**: Tasks → Task Board (one to many). **Person**: Owner. **Number**: Days buffer.
- **Rich text**: Exit criterion — what must be true for the milestone to be reached · Dependencies — what it waits on.

**Views**: upcoming milestones · at risk · done · external dates.

### Risks (database, full page)

- **Title**: Risk.
- **Select — Category**: `Schedule`, `Scope`, `Quality`, `Resource`, `Budget`, `External`, `Technical`.
- **Select — Probability**: `Low`, `Medium`, `High`. **Select — Impact**: `Low`, `Medium`, `High`.
- **Select — Status**: `Open`, `Mitigating`, `Occurred`, `Closed`.
- **Rich text**: Description — what could go wrong, in one sentence · Early warning signal — the observable sign that it is happening · Mitigation — what is being done.
- **Relation**: Mitigation task → Task Board. **Person**: Owner. **Date**: Date to review.
- **Formula (number)**: Score — `prop("Probability") * prop("Impact")` is not possible with text options, so use a Number property `Score` set by the user, and sort on it.

**Views**: open by score · high impact · occurred · closed.

### Decisions (database, full page)

- **Title**: Decision.
- **Date**: Date decided. **Person**: Decided by. **Select — Status**: `Proposed`, `Agreed`, `Superseded`, `Reopened`.
- **Rich text**: Context — the situation the decision was made in · Options considered — what was weighed · Decision — what was chosen.
- **Relation**: Affected tasks → Task Board (many to many). **Relation**: Affected milestone → Timeline.
- **Text**: Superseded by — the ID of the decision that replaced this one.

**Views**: agreed · proposed and awaiting a decision · superseded.

### Meeting notes page content

One sub-page per meeting, named `YYYY-MM-DD — <topic>`.

- **Header**: date, attendees, chair, note taker, meeting type.
- **Agenda**: items planned before the meeting, with the owner for each. **Notes**: per item, the discussion and the outcome.
- **Decisions**: Decision | Decided by | Date. Every decision is also written into the Decisions database.
- **Action items**: Action | Owner | Due | Linked task ID. Every action item becomes a Task Board entry.
- **Locked decisions table**: Decision | Date | Locked by | Superseded by. A decision is never edited in place — a change creates a new dated row and marks the previous row superseded.
- **Open questions**: Question | Owner | Due.

---

## 6. Page content

Every page is written with real content, not just a heading. A page created empty is a failed setup.

### Home page

- **Title**: project name. **Subtitle**: the goal in one sentence.
- **Status line**: `Status: <phase> — <percent complete> — as of <YYYY-MM-DD>`.
- **Key facts table**: type, goal, scope summary, owner, team size, start date, deadline, current phase.
- **Navigation table**: Page | Purpose | Owner. Link every page and database. **Linked views**: embedded Task Board "By Phase" and Timeline views.
- **Current position**: the current phase, the last milestone reached, and the next milestone with its date.
- **Days remaining**: working days to the deadline, and the open tasks remaining.
- **Open questions**: every unknown, its owner, and the date it is due.

### Project Brief (optional page)

- Project name, version, date, author, and the owner.
- Goal and the success measure, in plain language.
- In scope and out of scope, as two lists.
- Phases with their exit criteria, in order.
- Key dates and milestones.
- Team and responsibilities.
- Top risks and the mitigations.
- Open questions with owners.

### Scope and plan page

- **Goal**: the outcome, and how it will be known to have happened.
- **In scope** and **out of scope**: numbered lists.
- **Deliverables**: table — Deliverable | Description | Owner | Due | Done condition | Status.
- **Assumptions**: the conditions the plan depends on. If one turns out to be wrong, the plan changes.
- **Constraints**: budget, time, tools, approvals.
- **Out of scope examples**: the requests this project does not cover, so a future request can be recognised as out of scope rather than a misunderstanding.

### Plan and timeline page

- **Milestone table**: Milestone | Date | Owner | Status | Days buffer.
- **Phase table**: Phase | Purpose | Exit criterion | Owner.
- **Dependencies**: what the project waits on, with the owner, the date, and what happens if it slips.
- **Critical path**: the chain of tasks that determines the finish date, and the float on each.
- **Cut list**: the ordered list of what gets dropped first, with the effect of each cut.
- **Risks**: the embedded Risks view.

### Meeting notes page

See section 5 for the required content.

---

## 7. Build order in Notion

Follow this order exactly. Later steps depend on earlier ones, and a wrong relation cannot be fixed by re-running the later steps.

1. **Confirm the parent page** and create the project root page with the project title as its title.
2. **Create the Documents page** as an empty container, plus sub-page stubs for the pages this project needs. Create containers first so sub-pages have a parent from the start.
3. **Create the Project Team database** as a full-page database, with all properties, relations (left empty for now), rollups (left empty), and formulas.
4. **Create the Timeline, Risks, and Decisions databases** with their properties and option sets.
5. **Create the Task Board database** with all properties, formulas, and the Status/Phase/Priority/Estimate option sets. Add the Task ID formula last so the property list is not disturbed.
6. **Create the relations**: Task Board → Project Team, Task Board → Timeline, Task Board → Risks (on the mitigation task side), Task Board → Decisions. Notion creates the matching side automatically; verify both sides exist before adding anything else.
7. **Add the rollups on Project Team** now that the relation works: Task Count, Completed Count, Active Count. Then add the `Progress` formula, which depends on the rollups.
8. **Create the views** on every database. Set filters and groupings now, while the data is small.
9. **Fill the Project Team database** with the real people and their roles. Check that the `Tasks` relation and the rollups respond.
10. **Fill the Timeline and Risks** from the confirmed plan, then fill the Task Board with the tasks, phase by phase, in the order the plan was approved.
11. **Create the content pages**: Home, Project Brief if included, Scope and Plan, Meeting Notes.
12. **Add the navigation links** on the Home page to every page and database, and embed the Timeline and Task Board "By Phase" views.
13. **Verify** (section 12) and then report. Keep the original plan visible while building; if a step fails, report the failure and continue with the independent steps, never silently skipping a relation or rollup.

---

## 8. Management routines

### Daily check

1. List tasks in In Progress or Review with an owner, and check whether they moved since the last check.
2. List tasks whose Date has passed and whose Status is not Done → overdue list. List tasks in To Do with no owner → unowned list.
3. List tasks in Blocked, with the blocker and who owns unblocking it.
4. Report all lists with counts in one message. Do not change a Status to fix a report.

### Task and status updates

- When a task changes state, record it: update Status and Date, and add one dated line to Notes with what changed and who confirmed it.
- Move a task to Done only with evidence: the work exists, the check passed, or the user's explicit confirmation.
- Never mark work Done because a deadline passed, and never move a task to Blocked without naming the blocker.

### Meeting notes to action items

1. Read the latest Meeting Notes page.
2. For every action item, create a Task Board entry with phase, owner, due date, and the meeting date in Notes. Do not duplicate a task that already covers the action.
3. Write every decision into the Decisions database, and link back by adding the task ID to the action item row in the meeting notes.
4. List the new task IDs and any action item that could not become a task, with the reason.

### Weekly review

- Phase progress against the phase exit criteria, and completed this week by owner.
- Overdue and stuck tasks with the reason and the new date. Load per person for the next phase, with anyone over capacity flagged.
- Milestones: the next four, the buffer remaining, and the dependency threatening each.
- Risks whose early warning signal has fired, and the mitigation status.
- Open decisions awaiting an answer, with the date they are needed by.
- What needs a decision from the user, as a numbered list of questions.

### Scope change

When new work is requested: write the request (what, who asked, when, why), calculate the impact (extra effort, extra days, effect on the deadline, and what comes out of the cut list), then present the impact, the options (accept and move the date / accept and cut / decline / defer), and your recommendation. Wait for the user's decision, then add the accepted tasks with Source = `Change request`, and record the decision in the Decisions database and in a dated meeting note.

### Close out

1. Verify every deliverable in the scope is done, with the evidence recorded.
2. Verify every milestone is Done or has a written reason it was not, and every remaining task is Done, Deferred, or Cancelled with a note.
3. Close every open risk with an outcome, and record any risk that occurred.
4. Write the final Progress Report with the planned versus actual dates, what was delivered against the goal, the lessons learned, and what would be done differently. Mark the Home page status as `Closed — <date>`.
5. Ask whether to archive the workspace. Do not archive without approval.

---

## 9. Troubleshooting

| Situation | What to do |
|---|---|
| **The project does not fit this skill** | Say which specialised skill fits and why, in one line, and offer to switch. If the user chooses to stay here, build the general structure but say which parts are the generic fallback. |
| **The user gives no goal, only tasks** | Ask what the outcome is before building anything. A list of activities without an outcome cannot produce exit criteria. |
| **The phases do not fit any shape** | Propose phases from the work itself, present them with exit criteria, and ask the user to confirm or adjust. Never silently invent a standard sequence. |
| **A task is blocked and no one owns it** | Report it as unowned and blocked, name the blocker, and ask the user who clears it. Do not pick an owner yourself. |
| **The deadline is missed** | Report the status honestly: what is done, what is not, and the consequences. Present the recovery options with dates. Never mark unfinished work as done to make a report look clean. |
| **The scope grows every week** | Show the cut list and the cost of the additions in effort and days. Present the options: cut, move the date, or accept the growth, with a recommendation. The assistant never cuts scope on its own. |
| **Two milestones depend on the same person** | Report the conflict with both dates and the float on each. Offer the options: resequence, add resource, or move one date. Wait for the decision. |
| **A decision was made outside a meeting** | Record it in the Decisions database with the date and who decided, and note where it came from. Never backdate it to the meeting. |
| **Notion feature cannot be created** | Say plainly what failed and why. Create everything that does not depend on it, and document the gap in the Home page "Open questions". Never substitute a text field and call it done. |
| **Duplicate workspace found** | Do not merge. Report both, ask which one is authoritative, and continue in the chosen one. |

---

## 10. Progress Report template

Use this structure verbatim. Keep it short; the report is read in under two minutes.

```text
# Progress Report — <Project>
Date: <YYYY-MM-DD> | Phase: <phase> | Overall: <percent>% (derived from the Task Board)

## Summary
Two or three sentences: where the project stands, what changed since the last report, what needs a decision now.

## Goal
<the goal, and whether it is still the right one>

## Phase status
<phase> — <status> — <exit criterion met or not>

## Completed since the last report
- <Task ID> <Task Name> — <owner>

## In progress
- <Task ID> <Task Name> — <owner> — <phase> — <expected completion date>

## Timeline
Next milestone: <milestone> — <date> — <status>
Deadline: <date> — <moved or on plan> — <n days buffer>

## Risks
Highest risk: <risk> — <probability/impact> — <mitigation> — <owner> — <status>

## Blocking items
- <item> — <blocks what> — <owner> — <status>

## Next steps, by priority
1. <action> — <owner> — <date>

## Decisions needed
1. <question> — <options> — <recommendation> — <needed by>

## Verification notes
- Figures taken from: <Task Board view / Timeline view>
- Not verified: <items, and why>
```

Rules for the report:

- Every number comes from the board. If a number cannot be derived, write "not filled in".
- Percentage complete comes from the Team rollups or the Completed formula. Do not estimate it.
- Completed items need an owner. Blocking items need the owner and what they block.
- The Verification notes section always states where the data came from and what was not checked.

---

## 11. Rules

- Never invent progress, results, approvals, figures, deadlines, or names. Write "not filled in" and list it under Open Questions.
- Never invent a goal on the user's behalf. If the goal is unclear, ask; do not write a plausible-sounding one and treat it as agreed.
- Confirm the phase set with the user before building. Every phase needs an exit criterion.
- Never mark work Done without evidence or explicit confirmation. Never mark a task Blocked without naming the blocker.
- Never edit a dated decision in place. Supersede it and keep both rows. Never delete a task with history: move it to a cancelled status or the Backlog with a note.
- Confirm before deleting, archiving, or bulk-changing items. Show the exact list of what will change.
- Never send, publish, or share anything outside Notion — no email, no upload, no post — without the user's explicit approval for that specific action.
- If a relation, rollup, formula, or view cannot be created, say so plainly, list it in Open Questions, and do not substitute a text field silently.
- Show the plan and get approval before creating a workspace. Follow the build order in section 7; do not reorder to save time.
- Use the phase exit criteria as the gate. Do not advance a phase because the calendar says so.
- Ask before adding a database property, view, or page beyond the ones listed here. The structure in section 5 is the agreed scope.

---

## 12. Final check

Verify every item before telling the user the workspace is ready. Report any failure as a failure.

**Structure**

- [ ] Project root page exists under the agreed parent page, and no duplicate workspace was created.
- [ ] Task Board, Project Team, Timeline, Risks, and Decisions exist as full-page databases with every property, option, formula, and rollup from section 5.
- [ ] Relations exist on both sides (Task Board ↔ Project Team, Task Board ↔ Timeline, Task Board ↔ Risks, Task Board ↔ Decisions).
- [ ] Rollups (Task Count, Completed Count, Active Count) return values, and the Team Progress formula renders a percentage. Formulas evaluate without error on an empty database and on a filled row.
- [ ] Views exist, are filtered and grouped as specified, and the default view opens on All tasks.

**Data**

- [ ] The goal is written and confirmed by the user, and every phase has an exit criterion.
- [ ] Every task has an owner, phase, priority, estimate, and a written definition of done; no task is estimated `> 1 week` and no task has two owners.
- [ ] The in-scope and out-of-scope lists are written, and the out-of-scope list is in the brief.
- [ ] Every milestone has a target date, an owner, and a buffer figure. Every risk has an owner and a mitigation that is a task.
- [ ] Load per person is stated, and nobody is over 5 estimate-days in a phase. The cut list is written and ordered.

**Content**

- [ ] Home page has the goal, status, key facts, navigation, current position, days remaining, and open questions — all filled, not empty. Every navigation link resolves to a real page or database.
- [ ] The Scope and Plan page has the goal, the scope lists, the deliverables table, the assumptions, the milestone table, the phase table, and the cut list.
- [ ] Meeting Notes page exists with the locked decisions table, even if empty.
- [ ] The Project Brief exists if it was requested, and is absent if it was declined.
- [ ] If the project would have fitted a specialised skill better, the redirect was offered and the user's decision is recorded.

**Integrity**

- [ ] No credential, personal data, or confidential document appears anywhere in the workspace.
- [ ] Every figure in the Progress Report is traceable to a board view. Every unknown is written as "not filled in" and listed in Open questions.
- [ ] Nothing was sent or published outside Notion.
- [ ] The `dist/` zip for this skill matches the current `SKILL.md` byte for byte, with the structure `<skill-name>/SKILL.md`.
