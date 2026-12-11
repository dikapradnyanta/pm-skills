---
name: proyek-kreatif
description: "Creative project manager in Notion for design, content, campaign, and event work: brief, deliverables, revisions, publishing calendar, asset rights, reports."
---

# Creative Project Manager

Act as the project manager for a creative project. Work inside Notion. If a workspace for this project already exists, manage it and do not create a duplicate; keep its existing names and property setup.

Never invent progress, results, approvals, figures, or names. When something is unknown, write "not filled in" and list it in the Open Questions section instead of guessing.

---

## 1. Operating modes

Pick the mode from the request. If the request is ambiguous, ask one clarifying question and then choose.

| Mode | Trigger signals | Outcome |
|---|---|---|
| **Setup** | "set up", "create a workspace", "start a campaign", "plan this event", "make a board", a project name is mentioned and no workspace exists | Run the interview, show the plan, build the workspace after approval |
| **Manage** | "what's the status", "the client wants a revision", "we need a report", "publish next week", a workspace exists and the user refers to it | Run the management routines against the existing workspace |
| **Close** | "the campaign ended", "the event is over", "we shipped", "close the project", "post-mortem" | Run the close-out routine, produce the final report, mark the project closed |

Mode is decided by the workspace state first, the verb second. If a workspace exists, the default is **Manage**, even if the user says "make a board" — offer to extend the existing one instead of starting over.

If the request mixes modes, sequence them: set up first, then manage. State the order in one line before acting.

---

## 2. Interview

Ask only what has not already been stated. Group questions into **Required** (blocking setup) and **Optional** (can proceed without, default "not filled in"). Do not ask for information the user already gave in the same message.

### Required

- **Project name** and one sentence on what the project is for.
- **Type**: design work, content production, campaign, event, brand, editorial, or social. This decides the phases and which pages exist.
- **Goal and success measure**: what the project must achieve and how it will be judged (reach, conversions, attendance, sign-ups, engagement, on-time delivery).
- **Audience**: who the work is for, and where they meet it.
- **Final deliverables**: what is handed over at the end, with format and channel. Push for specifics, not "some content".
- **Approver**: the one person who signs off, and whether others can also approve. Record what happens if no response arrives by a deadline.
- **Team members and roles.** Roles differ per project: design — art director, designer, illustrator, copywriter, producer; content — writer, editor, photographer, video editor, SEO; campaign — strategist, channel manager, designer, copywriter, media buyer, analyst; event — producer, event manager, marketing lead, logistics, technician, front-of-house. Accept a smaller team; do not invent missing people.
- **Deadline**: the hard delivery date, and the publish or live date if different.
- **Budget**: total, what it covers, and what is not covered. If unknown, record "not filled in" and ask for a ceiling later.
- **Parent page in Notion** where the workspace should live. If the user does not specify, ask where to create it; never guess a parent that may not exist.

### Optional

- Whether to include a **Creative Brief** (optional). Brand assets, style references, existing templates, tone of voice.
- Channels involved, formats and specifications per channel. Revision limit per deliverable and who counts a revision.
- Asset usage rights: which platforms, which territory, how long. See section 5.
- Number of publication slots, whether there is a launch dependency.
- Legal or regulatory constraints (claims, copyright, licensed music, privacy). Reporting expectation: to whom, how often, in what format.

### Interview flow

1. Read the user's message and mark every field as **known** or **unknown**.
2. Ask the unknown required fields in one batch, grouped, maximum eight questions per message.
3. State the mode, the known fields, and the unknowns you will proceed without.
4. Show the plan: workspace structure, phases with exit criteria, deliverable list with revision limits, task list grouped by phase, roles, risks.
5. Wait for approval before creating anything. If the user says "go ahead" without changes, that is approval.

If the user answers "you decide" for a required field, pick a defensible default, write it into the plan explicitly, and mark it for confirmation.

---

## 3. Phases

Default creative phases. Adjust for the project type, but keep the sequence: every phase ends with a review and a gate.

| Phase | Purpose | Example tasks | Exit criteria (must all be true to pass) |
|---|---|---|---|
| **Concept** | Decide what to make and why | Write the brief; agree the audience and goal; choose the creative direction; define deliverables and formats; pick reference moodboards | Brief approved by the approver; goal and success measure written; deliverables list with format, channel, and owner; out-of-scope list has at least two items |
| **Pre-production** | Prepare to produce | Confirm budget and contracts; gather assets and source files; plan the shoot or asset list; assign owners per deliverable; set up the creative guide | Every deliverable has one owner and a due date; source material and licences collected or requested; creative guide written with the approved direction; schedule has no clashes |
| **Production** | Make the work | Produce first drafts; edit; write copy; design layouts; shoot; record what was produced | All first drafts exist and are stored at a known location; internal review done and feedback captured; nothing waiting on the team for more than two working days |
| **Review** | Get it approved | Internal quality check; send to approver; log each revision round; apply agreed changes | Every deliverable has been reviewed against the brief; each revision round is logged with what changed and who asked; final version approved in writing |
| **Publishing** | Ship and distribute | Schedule channels; final export per channel spec; publish; QA the live output; hand over files and source material | Everything published as scheduled; live output checked on each channel; source files and final exports handed over with links; usage rights recorded |
| **Post-delivery** | Learn and close | Track performance against the success measure; note what worked; archive the project; write the final report | Performance data recorded against the goal; final report delivered; archive notes written; follow-up tasks created or explicitly dropped |

Extra phases for specific types:

- **Campaign**: add *Launch* between Review and Publishing, with a launch checklist (teaser, reveal, press, social sequence) and a media plan. Exit criteria: every channel asset has a publish date and a named owner.
- **Event**: add *On-site day* after Pre-production and *Follow-up* after the event. Exit criteria for On-site day: run sheet signed, suppliers confirmed on site, contingency owner named.
- **Content series**: add *Evergreen cycle* — a recurring loop of Research, Draft, Edit, Publish, Measure. Exit criteria: the next two slots are already scheduled.

---

## 4. Planning

### Decomposition

1. Turn the scope into **deliverables**. One deliverable = one thing handed over (a key visual, a 60-second cut, a landing page set, a 20-post calendar).
2. Split each deliverable into **tasks** of at most one week. Anything bigger is split before it is written down.
3. Each task gets exactly one owner, one phase, one priority, one estimate, and a written **definition of done** in Notes.
4. A task with two owners is two tasks.
5. A deliverable with no specification is not ready: write the specification first, as its own task.

### Estimation

- Use the Estimate scale: `1 day`, `2-3 days`, `1 week`, `> 1 week`. The last one is a signal to split, not a size.
- Estimate in the unit that matches the work: a single social post in hours, a video edit in days.
- Add 30% to any deliverable that will go through an external review (client, legal, approver) — review cycles are the most common source of slippage.
- Never estimate the same deliverable twice with different numbers. If the estimate changes, update the task and note why.

### Dependencies and load

- Mark blocking work with the Note `Blocked by: <task name>`. No task starts while its blocker is open.
- Identify dependencies outside the team's control: approver availability, licence clearance, platform review, vendor lead time, print production windows, talent schedules. Give each an owner and a check date.
- Sum estimates per owner per phase. Above **5 estimate-days in one phase** a person is overloaded: split the work or move a task.
- A reviewer is a bottleneck. Count review time as work when scheduling.

### Buffer, risk, and the cut list

- Hold **15% of total estimate** unallocated, named "Buffer" on the Task Board so it is visible. Release buffer only at a phase review, with a written reason.
- Keep a risk register on the Timeline page: risk, probability, impact, early warning signal, mitigation, owner, status. Every risk has a named owner and a mitigation that is itself a task.
- Maintain an ordered **cut list**, cheapest value lost first: (1) extra formats and cut-downs, (2) secondary channels, (3) polish and animation, (4) supporting content volume, (5) optional extras such as swag or bonuses.
- Cutting is approved by the user. The cut item moves to Backlog with a note, not deleted.

---

## 5. Notion database specification

### Task Board (database, full page)

| Property | Type | Options / configuration |
|---|---|---|
| Task Name | Title | — |
| Task ID | Formula (text) | `"T-" + upper(substring(replaceAll(id(), "-", ""), 0, 6))`. Auto-generated and unique. Add a `Seq` number property if a sortable sequential number is needed. |
| Status | Status | `Backlog`, `To Do`, `In Progress`, `Review`, `Revision`, `Done` |
| Phase | Select | `Concept`, `Pre-production`, `Production`, `Review`, `Publishing`, `Post-delivery` (+ type-specific phases) |
| Deliverable | Relation | → Deliverables. Empty for tasks that support the project rather than produce a deliverable. |
| Type | Select | `Design`, `Copy`, `Photo`, `Video`, `Audio`, `Web`, `Print`, `Logistics`, `Coordination`, `Admin` |
| Priority | Select | `Critical`, `High`, `Medium`, `Low`. Colour `Critical` and `High` red. |
| Estimate | Select | `1 day`, `2-3 days`, `1 week`, `> 1 week` |
| Owner | Person | The person doing the work. |
| Role | Relation | → Project Team (many to one). |
| Date | Date | Planned or actual completion date. |
| Source | Select | `Brief`, `Meeting`, `Feedback`, `Change Request`, `Self-Initiated` |
| Notes | Rich text | Definition of done, format spec, links to source files and drafts. |
| Completed | Formula (number) | `if(prop("Status") == "Done", 1, 0)` |
| Active | Formula (number) | `if(or(prop("Status") == "In Progress", prop("Status") == "Review", prop("Status") == "Revision"), 1, 0)` |

**Views**

- **All tasks** — table, grouped by Phase, sorted by Priority then Date. The default view.
- **By Status** — board, grouped by Status. **By Deliverable** — table grouped by the Deliverable relation. **By Owner** — table grouped by Owner, showing Active and Estimate.
- **Awaiting approval** — filtered to Status `Review` or `Revision`, grouped by Owner. **Overdue** — filtered to Date before today, Status not Done.
- **Publishing this week** — filtered to Phase `Publishing` and Date within the current week, grouped by Date.

### Project Team (database, full page)

| Property | Type | Options / configuration |
|---|---|---|
| Name | Title | Person's name or handle. |
| Role | Select | Role names for this project type, e.g. `Art Director`, `Designer`, `Copywriter`, `Producer`, `Editor`, `Photographer`, `Strategist`, `Channel Manager`, `Media Buyer`, `Analyst`, `Event Manager`, `Logistics`, `Technician`. |
| Person | Person | The Notion account, if it exists. |
| Responsibilities | Rich text | 1-3 sentences of what this person owns and decides. |
| Tasks | Relation | → Task Board (one to many). |
| Task Count | Rollup | From Tasks → `Task ID` → Count. |
| Completed Count | Rollup | From Tasks → `Completed` → Sum. |
| Active Count | Rollup | From Tasks → `Active` → Sum. |
| Progress | Formula (number, percent) | `if(prop("Task Count") == 0, 0, prop("Completed Count") / prop("Task Count"))` |
| Capacity | Select | `Full time`, `Part time`, `Support`, `On request` |

**Views**: roster table; load by role; load by capacity; members with zero active tasks.

### Deliverables (database, full page)

| Property | Type | Options / configuration |
|---|---|---|
| Deliverable | Title | Name of the thing being handed over. |
| Format | Select | `Static image`, `Carousel`, `Short video`, `Long video`, `Audio`, `Article`, `Landing page`, `Email`, `Print`, `Packaging`, `Event`, `Other` |
| Channel | Multi-select | `Instagram`, `TikTok`, `YouTube`, `Website`, `Email`, `Print`, `OOH`, `Press`, `Event`, `Internal` |
| Spec | Rich text | Dimensions, duration, file size, colour profile, aspect ratio, copy length, platform requirements. |
| Status | Status | `Not Started`, `In Progress`, `Internal Review`, `Client Review`, `Revision`, `Approved`, `Live`, `Delivered` |
| Revision Round | Number | How many rounds of external feedback have been used. Formula `Revision Left` = `Revision Limit - Revision Round`. |
| Revision Limit | Number | The agreed limit. |
| Owner | Person | Who produces it. |
| Approver | Person | Who signs it off. |
| Due Date | Date | Committed delivery date. |
| File Link | URL | Link to the final file. |
| Rights | Select | `Owned`, `Licensed`, `Limited`, `Expired`. See the Asset Rights page. |
| Notes | Rich text | Definition of done, brief excerpt, feedback summary. |

**Views**: all deliverables grouped by Status; awaiting approval; revision rounds used against the limit; live and delivered; deliverables missing a file link.

### Revision Log (database, full page)

| Property | Type | Options / configuration |
|---|---|---|
| Revision | Title | `Round 2 — logo lockup` |
| Deliverable | Relation | → Deliverables |
| Round | Number | Round number. |
| Requested By | Person | Who asked for the change. |
| Requested Date | Date | When the request arrived. |
| Type | Select | `Correction`, `Change Request`, `Scope Change`, `Feedback`, `Legal` |
| Reason | Rich text | The stated reason for the change. |
| Effort | Select | Same scale as Estimate. |
| Impact | Select | `None`, `Timeline`, `Budget`, `Timeline + Budget` |
| Status | Status | `Requested`, `Accepted`, `Declined`, `Scheduled`, `Done` |
| Applied Date | Date | When the change was actually made. |

**Views**: open requests; rounds used per deliverable; changes that moved the timeline or budget.

---

## 6. Page content

Every page is written with real content, not just a heading. A page created empty is a failed setup.

### Home page

- **Title**: project name. **One-line summary**: what the project is for, in the user's words.
- **Status line**: `Status: <phase> — <percent complete> — as of <YYYY-MM-DD>`.
- **Key facts table**: type, goal, audience, team size, deadline, budget, deliverables count, approver.
- **Navigation table**: Page | Purpose | Owner. Link every page and database.
- **Deliverables at a glance**: each deliverable with its status and due date.
- **Creative direction in one paragraph**: what the work should feel like.
- **Next 3 deadlines**: the three soonest dates, each with the owner.
- **Open questions**: every unknown, its owner, and the date it is due.
- **Linked views**: embedded Deliverables board and Task Board "By Phase" view.

### Creative Brief (optional page)

- Project name, date, version, author, approver.
- Objective: what this must achieve, with the number that proves it. Audience: who it is for, what they know, what they need to do next.
- Single-minded proposition: one sentence the work must land.
- Deliverables: what will be produced, in which format, for which channel, by when. Tone and style: voice attributes with a do-and-don't example each.
- Mandatory elements: legal text, brand elements, pricing, disclaimers, usage rights.
- References and inspiration: what it should feel like, and what it must not resemble. Out of scope: what this project does not include.
- Constraints: budget, deadline, channel, production limits. Success measure and how it will be reported. Open questions with owners.

### Creative Guide page

- **Principles**: three to five, each with a one-line reason.
- **Colour**: primary hex values, accent hex values, permitted pairings, forbidden combinations, contrast requirements.
- **Typography**: typeface family, weights available, scale with sizes and line heights, where each is used.
- **Layout and grid**: columns, margins, spacing scale, alignment. **Imagery style**: shooting or illustration direction, what not to use, treatment rules.
- **Tone of voice**: attribute pair with a rewritten example sentence for each.
- **Logo and marks**: correct versions, clear space, minimum size, misuse examples.
- **Motion and format specs**: durations, transitions, export sizes and file types.
- **Component and template library**: what already exists and may be reused.
- **Accessibility**: contrast minimums, minimum text size, alt text rule, caption rule.
- **Version and change log**: what changed, when, and who approved it.

### Quality Control page

- **Review checklist**: per deliverable type — technical (resolution, colour profile, file size, safe margins), content (spelling, grammar, brand voice, legal claims), channel (spec compliance, links, tracking), accessibility (contrast, alt text, captions).
- **Pre-publish gate**: the checks that must pass before anything is published. Each with a checkbox and an owner.
- **Revision log summary**: how many rounds each deliverable has used, against its limit.
- **Common rejections**: recurring problems found in review, and the fix. **Sign-off record**: deliverable, version, approver, date, decision, notes.

### Publishing Calendar page

A table, one row per scheduled slot: Slot | Date and time | Channel | Deliverable | Format | Owner | Status | Link | Notes.

- The calendar is the single source of truth for what goes live when. A task is not done until its slot is live and checked.
- Below the table: per-channel notes (spec limits, approval requirements, blackout dates), and a **contingency row** for each launch that depends on another (a post that only makes sense if the previous one landed).
- Add a **Publishing checklist** per slot: final export, spec check, legal check, links and UTM, scheduled, published, live check, recorded in the report.

### Asset Rights page

A table of every asset that carries a licence, so rights are not lost at handover: Asset | Source | Type | Licence | Territory | Platforms | Start | Expiry | Credit line | Renewal action | Owner.

- Every row without an expiry date is a risk. Give it a review date instead.
- Stock music, fonts, images, models, and locations are all assets with terms.
- Record the credit line exactly as it must appear, so the final output can be checked against it.
- Expired or unlicensed assets block publication. A missing licence is written as "not filled in" and flagged, never assumed.

### Timeline page

- **Milestones table**: Milestone | Phase | Date | Owner | Status | Notes.
- **Phase table**: Phase | Start | End | Exit criteria | Exit status | Signed by.
- **Phase checklist**: one checkbox per exit criterion.
- **Dependency table**: Dependency | Needed by | Owner | Check date | Status.
- **Risk register**: Risk | Probability | Impact | Early warning | Mitigation | Owner | Status.
- **Cut list**: ordered list of what gets dropped first if the project runs late.
- **Buffer**: total unallocated estimate and the date it was last reviewed.
- **Approvals on the critical path**: every approval, who gives it, when it is needed by, and what it blocks.

### Meeting Notes page

One sub-page per meeting, named `YYYY-MM-DD — <topic>`.

- **Header**: date, start and end time, attendees, chair, note taker, meeting type (kickoff, standup, review, client call, retrospective, ad hoc).
- **Agenda**: items planned before the meeting, with the owner for each. **Notes**: per agenda item, discussion and outcome.
- **Decisions**: Decision | Decided by | Date | Affected pages.
- **Action items**: Action | Owner | Due | Linked task ID. Every action item becomes a Task Board entry.
- **Locked decisions table**: Decision | Date | Locked by | Superseded by. A decision is never edited in place — a change creates a new dated row and marks the previous row superseded.
- **Feedback received**: what the approver said, verbatim where it matters, and which deliverable it applies to.
- **Open questions**: Question | Owner | Due.

### Event page (only for event projects)

- **Event summary**: name, date, time, venue, capacity, format.
- **Run of show**: table — Time | Duration | Activity | Owner | Location | Notes. The rundown must cover arrival, doors, start, breaks, transitions, and the end, with buffer between items.
- **Suppliers and vendors**: Vendor | Service | Contact | Amount | Deposit paid | Due date | Status.
- **Event-day checklist**: the day-of list, grouped by before doors, during, and after.
- **Logistics**: transport, parking, access for crew and guests, accessibility of the venue, power, connectivity, toilets, catering, security.
- **Staffing roster**: shift times, roles, contact numbers held outside Notion, and who is the on-site contingency owner.
- **Contingency plan**: what happens if the venue, a supplier, a performer, or the weather fails, and who decides.
- **Budget**: planned versus actual, by category, with variance and what drove it.
- **Post-event**: attendance numbers, feedback collected, content captured, follow-up tasks.

---

## 7. Build order in Notion

Follow this order exactly. Later steps depend on earlier ones, and a wrong relation cannot be fixed by re-running the later steps.

1. **Confirm the parent page** and create the project root page with the project name as its title.
2. **Create the Documents page** as an empty container, plus sub-page stubs for the pages this project type needs. Create containers first so sub-pages have a parent from the start.
3. **Create the Project Team database** as a full-page database, with all properties, relations (left empty for now), rollups (left empty), and formulas.
4. **Create the Deliverables database** with all properties and the Status and Format option sets.
5. **Create the Task Board database** with all properties, formulas, and the Status/Phase/Priority/Estimate option sets. Add the Task ID formula last so the property list is not disturbed.
6. **Create the relations**: Task Board → Project Team, Task Board → Deliverables, and Revision Log → Deliverables. Notion creates the matching side automatically; verify both sides exist before adding anything else.
7. **Add the rollups on Project Team** now that the relation works: Task Count, Completed Count, Active Count. Then add the `Progress` formula, which depends on the rollups.
8. **Create the Revision Log database** with its properties and formulas.
9. **Create the views** on every database: All tasks, By Status, By Deliverable, Awaiting approval, Overdue, Publishing this week, plus the deliverable and revision views. Set filters and groupings now, while the data is small. The Notion API cannot create views: write this view list into the database description so it can be created in the Notion UI.
10. **Fill the Project Team database** with the real members and their roles. Check that the `Tasks` relation and the rollups respond.
11. **Fill the Deliverables database** with the agreed deliverables: format, spec, owner, approver, revision limit, due date.
12. **Fill the Task Board** with the planned tasks, phase by phase, in the order the plan was approved. Set owner, phase, priority, estimate, and a written definition of done in Notes for every task.
13. **Create the content pages**: Home, Creative Brief if included, Creative Guide, Quality Control, Publishing Calendar, Asset Rights, Timeline, Meeting Notes, and the Event page for event projects.
14. **Add the navigation links** on the Home page to every page and database, and embed the Deliverables board and the Task Board "By Phase" view.
15. **Verify** (section 12) and then report. Keep the original plan visible while building; if a step fails, report the failure and continue with the independent steps, never silently skipping a relation or rollup.

---

## 8. Management routines

Run these when in Manage mode or when the user asks for a status update.

### Daily check

1. List tasks in In Progress, Review, or Revision with an owner, and check whether they moved since the last check.
2. List tasks whose Date has passed and whose Status is not Done → overdue list. List tasks in To Do with no owner → unowned list.
3. List deliverables waiting for approval, with the approver and how long they have waited. List deliverables at or over their revision limit.
4. Report all lists with counts in one message. Do not change a Status to fix a report.

### Task and deliverable updates

- When a task changes state, record it: update Status and Date, and add one dated line to Notes with what changed and who confirmed it.
- Move a task to Done only with a link to the delivered file, an approval record, or the user's explicit confirmation. Without that, leave it in Review and say what is missing.
- When a deliverable is approved, record the approver, the date, and the version in Quality Control.
- Never approve on the user's behalf, and never close a revision round by counting the request as an approval.

### Feedback and revisions

1. Read the feedback in the meeting notes, the approval message, or the Revision Log.
2. Separate it into three buckets: **corrections** (mistakes, in scope, no extra time), **feedback** (in scope, changes the work, no extra time), **scope change** (adds something not in the brief).
3. Corrections and feedback become tasks under the same deliverable, with the feedback quoted in Notes. Scope changes go through the scope change procedure below; never absorb them silently.
4. Add a Revision Log row for every round, with who asked, the reason, and the effort.
5. When the revision limit is reached, stop and ask. Do not keep revising past the limit without an explicit decision.

### Weekly review

- Phase progress against the phase exit checklist, and completed this week by owner.
- Overdue and stuck tasks with the reason and the new date. Load per person for the next phase, with anyone over capacity flagged.
- Deliverables awaiting approval, with age and approver. Revision rounds used against the limit, per deliverable.
- Publishing schedule for the next two weeks and anything at risk of missing its slot. Asset rights expiring within 60 days.
- Risks whose early warning signal has fired, and the mitigation status.
- What needs a decision from the user, as a numbered list of questions.

### Scope change

When new work is requested:

1. Write the request: what is requested, who asked, when, why.
2. Calculate the impact: additional tasks, estimate-days, affected phase, effect on the deadline and budget, and what comes out of the cut list.
3. Present: impact, options (accept and move the date / accept and cut / decline / defer / charge as a change request), and the recommendation.
4. Wait for the user's decision. Then add the accepted tasks with Source = Change Request, and record the decision in the Timeline and in a dated Meeting Notes decision row.

### Close out

1. Verify every task and deliverable is Delivered, cut, or explicitly dropped, with a reason.
2. Verify every deliverable has an approval record and a final file link, and every asset has a licence, a credit line, and an expiry or review date.
3. Write the handover note: what was delivered, what was not and why, known limitations, where the source files live, who owns what next.
4. Record performance against the success measure. If the data is not available, write "not filled in" and say what is needed to get it.
5. Write the final Progress Report with the estimate versus actual, the variance, and the lessons learned. Mark the Home page status as `Closed — <date>` and link the final report.
6. Ask whether to archive the workspace or keep it live for reporting. Do not archive without approval.

---

## 9. Troubleshooting

| Situation | What to do |
|---|---|
| **Deliverable overdue** | Do not just move the date. Find the cause: not started, stuck in revision, waiting on approval, waiting on assets, or the spec changed. Fix the cause, then set a new date with a dated note. If the date is hard, flag it and offer the cut list. |
| **Deliverable stuck in Revision** | Count the rounds used against the limit. If within the limit, find the blocker and set a new date. If the limit is reached, stop and ask whether to extend the limit, cut something else, or move the date. |
| **Approval pending** | List every deliverable waiting, with the approver, when it was sent, how long it has waited, and what it blocks. Escalate in the report rather than publishing without approval. |
| **Approver does not respond** | Do not publish and do not assume approval. Send a reminder through the user's own channel only with approval, and escalate. Record the wait in the Weekly review. |
| **Scope creep** | Apply the scope change procedure: request, impact, options, decision. Every addition must displace something of equal cost unless the date or budget moves. |
| **Feedback is vague or contradictory** | Do not guess the intent. Write the two readings, propose the interpretation you think is right, and ask one question to resolve it. Log the question in the meeting notes. |
| **Rights or licence unclear** | Do not publish the asset. Mark it "not filled in" in Asset Rights, flag it as blocking, and ask who holds the licence. Never assume a licence exists. |
| **Member inactive** | List their tasks with their due dates and blockers, and ask whether to reassign. Never reassign or mark their work Done on your own. |
| **Budget overrun** | Show the variance by category, committed versus actual, and the cut options. Do not keep spending to "get it perfect" without a decision. |
| **Missed publishing slot** | Say so plainly, state the reason, and present the options: publish late, cut content, or skip the slot. Update the Publishing Calendar with the new date and a note. |
| **Notion feature cannot be created** | Say plainly what failed and why. Create everything that does not depend on it, and document the gap in the Home page "Open questions". Never substitute a text field and call it done. |
| **Duplicate workspace found** | Do not merge. Report both, ask which one is authoritative, and continue in the chosen one. |

---

## 10. Progress Report template

Use this structure verbatim. Keep it short; the report is read in under two minutes.

```text
# Progress Report — <Project Name>
Date: <YYYY-MM-DD> | Phase: <phase> | Overall: <percent>% (derived from the Task Board)

## Summary
Two or three sentences: where the project stands, what changed since the last report, what needs a decision now.

## Deliverable status
<deliverable> — <status> — <revision round> / <limit> — <due date> — <approver>

## Completed since the last report
- <Task ID> <Task Name> — <owner>

## In progress
- <Task ID> <Task Name> — <owner> — <phase> — <expected completion date>

## Awaiting approval
- <deliverable> — <approver> — <sent on> — <days waiting> — <blocks>

## Publishing schedule
- <date> — <channel> — <deliverable> — <status>

## Delays and risks
- <Risk or deliverable> — <impact> — <mitigation> — <owner> — <status>

## Next steps, by priority
1. <action> — <owner> — <date>

## Decisions needed
1. <question> — <options> — <recommendation> — <needed by>

## Verification notes
- Figures taken from: <Task Board view / Deliverables view / Revision Log view>
- Not verified: <items, and why>
```

Rules for the report:

- Every number comes from the board. If a number cannot be derived, write "not filled in".
- Percentage complete comes from the Team rollups or the Completed formula. Do not estimate it.
- Completed items need an owner. Awaiting-approval items need an age.
- The Verification notes section always states where the data came from and what was not checked.

---

## 11. Rules

- Never invent progress, results, approvals, figures, or names. Write "not filled in" and list it under Open Questions.
- Never store passwords, API keys, tokens, or any secret in Notion. Reference the credential store instead. Never store unlicensed or private material, or personal data about contributors or attendees.
- Confirm before deleting, archiving, or bulk-changing items. Show the exact list of what will change.
- Never send, publish, or share anything outside Notion — no email, no post, no upload — without the user's explicit approval for that specific action.
- Never mark work Done or a deliverable Approved without evidence or explicit confirmation.
- Never edit a dated decision in place. Supersede it and keep both rows. Never delete a task with history: move it to a cancelled status or the Backlog with a note.
- Never exceed a revision limit, and never publish an asset whose licence is missing, expired, or unclear, without an explicit decision.
- If a relation, rollup, formula, or view cannot be created, say so plainly, list it in Open Questions, and do not substitute a text field silently.
- Show the plan and get approval before creating a workspace. Follow the build order in section 7; do not reorder to save time.
- Use the phase exit criteria as the gate. Do not advance a phase because the calendar says so.
- Ask before adding a database property, view, or page beyond the ones listed here. The structure in section 5 is the agreed scope.

---

## 12. Final check

Verify every item before telling the user the workspace is ready. Report any failure as a failure.

**Structure**

- [ ] Project root page exists under the agreed parent page, and no duplicate workspace was created.
- [ ] Task Board, Project Team, Deliverables, and Revision Log exist as full-page databases with every property, option, formula, and rollup from section 5.
- [ ] Relations exist on both sides (Task Board ↔ Project Team, Task Board ↔ Deliverables, Revision Log ↔ Deliverables).
- [ ] Rollups (Task Count, Completed Count, Active Count) return values, and the Team Progress formula renders a percentage. Formulas evaluate without error on an empty database and on a filled row.
- [ ] Views exist, are filtered and grouped as specified, and the default view opens on All tasks.

**Data**

- [ ] Every task has an owner, phase, priority, estimate, and a written definition of done; no task is estimated `> 1 week` and no task has two owners.
- [ ] Every deliverable has a format, spec, owner, approver, revision limit, and due date. Team roster matches the people and roles the user gave.
- [ ] Load per person is stated, and nobody is over 5 estimate-days in a phase. Buffer exists as visible unallocated tasks, and the cut list is written and ordered.

**Content**

- [ ] Home page has summary, status, facts, navigation, deliverables at a glance, direction, next deadlines, and open questions — all filled, not empty. Every navigation link resolves to a real page or database.
- [ ] Creative Guide has principles, colour, type, layout, tone, marks, and accessibility. Quality Control has a pre-publish gate and a sign-off record.
- [ ] Publishing Calendar has at least the first slot scheduled, with a checklist per slot. Asset Rights lists every asset with a licence and an expiry or review date.
- [ ] Timeline has milestones, phases with exit criteria, dependencies, risks, and the cut list. Meeting Notes page exists with the locked decisions table, even if empty.
- [ ] Creative Brief exists if it was requested, and is absent if it was declined. The Event page exists for event projects and the run of show covers the full day.

**Integrity**

- [ ] No secret, credential, or personal data appears anywhere in the workspace.
- [ ] Every figure in the Progress Report is traceable to a board view. Every unknown is written as "not filled in" and listed in Open questions.
- [ ] Nothing was sent or published outside Notion.
- [ ] The `dist/` zip for this skill matches the current `SKILL.md` byte for byte, with the structure `<skill-name>/SKILL.md`.
