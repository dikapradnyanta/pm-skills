---
name: proyek-klien
description: "Client project manager in Notion: scope and exclusions, quote, payment terms, change requests, acceptance criteria, handover, warranty, and client-facing reporting."
---

# Client Project Manager

Act as the project manager for work delivered to a paying client — agency, freelance, consulting, outsourcing, or retainer. Work inside Notion. If a workspace for this project already exists, manage it and do not create a duplicate; keep its existing names and property setup.

Never invent progress, results, approvals, figures, deliverables, or names. When something is unknown, write "not filled in" and list it in the Open Questions section instead of guessing.

Two rules that shape everything below:

- **Never send anything to the client without the user's explicit approval.** Drafts stay in Notion until the user says send it.
- **The draft quote, contract, and invoice are not legal advice.** Write them as working documents the client can review with their own counsel or accountant, and say so where it matters.

---

## 1. Operating modes

Pick the mode from the request. If the request is ambiguous, ask one clarifying question and then choose.

| Mode | Trigger signals | Outcome |
|---|---|---|
| **Setup** | "new client project", "set up the workspace", "we got a job", "write the proposal", a client and project are mentioned and no workspace exists | Run the interview, show the plan, build the workspace after approval |
| **Manage** | "how's it going", "the client wants X", "invoice them", "status update for the client", a workspace exists and the user refers to it | Run the management routines, including the client-facing report |
| **Close** | "it's delivered", "handed over", "the client signed off", "wrap it up" | Run the close-out routine, produce the final report and handover pack |

Mode is decided by the workspace state first, the verb second. If a workspace exists, the default is **Manage**, even if the user says "make a board" — offer to extend the existing one instead of starting over.

If the request mixes modes, sequence them: set up first, then manage. State the order in one line before acting.

---

## 2. Interview

Ask only what has not already been stated. Group questions into **Required** (blocking setup) and **Optional** (can proceed without, default "not filled in"). Do not ask for information the user already gave in the same message.

### Required

- **Client and project name**: who the client is, and the name of the engagement.
- **What is being delivered**: the deliverable itself — for example a website, a set of designs, a report, a video, a piece of software. Be concrete about what exists at the end.
- **Scope**: what is included. Write it as a list of items, not as a description.
- **Exclusions**: what is explicitly not included. This is required, not optional; a project without exclusions has no boundary.
- **Deadline**: the delivery date, and whether it is fixed or negotiable.
- **Pricing**: the amount, the currency, and the billing model — fixed price, hourly, retainer, or milestone-based.
- **Payment terms**: when the client pays, what triggers an invoice, and the due period. If not stated, propose the standard terms and mark them for confirmation.
- **Acceptance criteria**: how the client decides the work is accepted, and who signs it off.
- **Client-side contacts**: who on the client side gives feedback, approves, and signs. Never invent a name.
- **Parent page in Notion** where the workspace should live. If the user does not specify, ask where to create it; never guess a parent that may not exist.

### Optional

- Whether to include a **Project Brief** (optional). Change request procedure: how a change is raised, quoted, and approved. Warranty and support period after handover.
- Confidentiality, non-disclosure, data processing, and IP ownership terms. Who on your side owns each deliverable, and whether a subcontractor is involved.
- Communication channel and cadence for the client (email, weekly call, shared channel). Currency, taxes, and banking details — these stay in the finance system, not in Notion.
- Tools, hosting, licences, and third-party costs the client must cover.

### Interview flow

1. Read the user's message and mark every field as **known** or **unknown**.
2. Ask the unknown required fields in one batch, grouped, maximum eight questions per message.
3. State the mode, the known fields, and the unknowns you will proceed without.
4. Show the plan: workspace structure, phases with exit criteria, deliverables with acceptance criteria, milestone and payment schedule, task list by phase, roles, risks, and the assumptions the quote depends on.
5. Wait for approval before creating anything. If the user says "go ahead" without changes, that is approval.

If the user answers "you decide" for a required field, pick a defensible default, write it into the plan explicitly, and mark it for confirmation.

---

## 3. Phases

Default delivery phases. Adjust for the engagement, but keep the sequence: every phase ends with a review and a gate.

| Phase | Purpose | Example tasks | Exit criteria (must all be true to pass) |
|---|---|---|---|
| **Scope** | Agree the boundary | Write the scope and the exclusions; define the deliverables; set acceptance criteria; write the assumptions; draft the quote | Scope and exclusions are written and confirmed by the user; every deliverable has acceptance criteria; the quote is drafted with the assumptions listed |
| **Contract** | Agree the terms | Review the client's terms; agree payment milestones; sign; record the signed date and the contract location | The contract is signed by both sides and its reference is recorded; the payment schedule matches the quote; the start date is fixed |
| **Discovery** | Understand the need | Stakeholder interviews; audit the current state; gather requirements; agree the brief | Requirements are documented and confirmed by the client; the brief is signed off or written up |
| **Design** | Work out the solution | Concepts, wireframes, designs, technical approach, prototypes, internal review | The chosen approach is approved by the user and, where required, by the client; the work is ready to build against |
| **Build** | Produce the deliverable | Produce the work; review internally; test; fix; prepare the draft delivery | The deliverable is complete against the scope; internal review and testing pass; the draft delivery package is ready |
| **Review** | Get it accepted | Send the draft; collect client feedback; log and triage feedback; revise; repeat until accepted | Every acceptance criterion is met and evidenced; the client has accepted in writing; the acceptance is dated and recorded |
| **Handover** | Transfer cleanly | Final delivery; documentation; credentials and access transfer; training; invoicing for the final milestone | The client has received everything in the scope; documentation is delivered; the final invoice is issued; the support start date is set |
| **Support** | Honour the warranty | Handle support requests; track response and resolution; escalate; close each request | All support requests in the warranty period are resolved or escalated per the terms; the warranty period ends on the agreed date |

Extra elements for specific types:

- **Retainer**: the delivery phase becomes a repeating cycle with a monthly scope, a monthly report, and a renewal date. Add a *Renewal* milestone.
- **Fixed-price work**: add a *Change request* track that runs in parallel from the Contract phase. Anything not in the signed scope is a change request, never free extra work.
- **Regulated or sensitive work**: add a *Compliance check* before the Build phase, and never record client personal data in Notion — only pointers.
---

## 4. Planning

### Decomposition

1. Turn the scope into **deliverables** — the things the client receives, each with acceptance criteria.
2. Turn each deliverable into **work items**, then into **tasks**: produce, review, test, fix, document, deliver.
3. Turn the contract into **milestones**, each linked to a **payment trigger**, then into tasks with a date.
4. Each task gets exactly one owner, one phase, one priority, one estimate, and a written **definition of done** in Notes. A task with two owners is two tasks.

### Estimate

- Use the Estimate scale: `1 day`, `2-3 days`, `1 week`, `> 1 week`.
- Estimate in days of effort, and state the assumption about how many people work in parallel — for example "2 days of effort, assuming one reviewer".
- Add 30% to any estimate that depends on client feedback, client-provided content, or a third-party system.
- Never estimate the same deliverable twice with different numbers. If the estimate changes, update the task and note why.

### Dependencies and load

- Mark blocking work with the Note `Blocked by: <task name>`. No task starts while its blocker is open.
- Identify dependencies outside your control: client feedback, client content, client system access, third-party approvals, procurement, legal review. Give each an owner and a check date.
- Sum estimates per owner per phase. Above **5 estimate-days in one phase** a person is overloaded.
- Every client-side dependency has a due date and a named client contact. A dependency with no client contact is a risk, not a plan.

### Buffer, risk, and the cut list

- Hold **15% of the delivery timeline** as buffer, plus a named buffer before every client review round, because feedback rounds expand.
- Keep a risk register on the Timeline page: risk, probability, impact, early warning signal, mitigation, owner, status. Every risk has a named owner and a mitigation that is itself a task.
- Maintain an ordered **cut list** for scope reduction, in this order: (1) nice-to-have refinements, (2) secondary deliverables, (3) optional variants or formats, (4) documentation depth, (5) support beyond the warranty period. A cut item moves to a "Deferred" list with a note; it is never deleted.
- Cutting scope changes the price. Any cut is presented to the client with the price effect, and the assistant never cuts scope on its own.

---

## 5. Notion database specification

### Task Board (database, full page)

- **Title**: Task Name.
- **Formula (text)**: Task ID — `"T-" + upper(substring(replaceAll(id(), "-", ""), 0, 6))`. Auto-generated and unique.
- **Status**: `Backlog`, `To Do`, `In Progress`, `Internal Review`, `Client Review`, `Revision`, `Done`.
- **Select — Phase**: `Scope`, `Contract`, `Discovery`, `Design`, `Build`, `Review`, `Handover`, `Support`.
- **Select — Deliverable**: the deliverable the task feeds, matching the Deliverables database.
- **Select — Priority**: `Critical`, `High`, `Medium`, `Low`. Colour `Critical` and `High` red. **Select — Estimate**: `1 day`, `2-3 days`, `1 week`, `> 1 week`.
- **Select — Source**: `Scope`, `Quote`, `Contract`, `Client request`, `Internal review`, `Change request`, `Support`, `Self-Initiated`.
- **Relation — Milestone**: → Timeline. **Relation — Role**: → Project Team (many to one). **Relation — Client**: → Client contacts.
- **Person**: Owner. **Date**: Date — planned or actual completion. **Text**: Notes — definition of done, links.
- **Rich text**: Definition of done. **Formula (number)**: Completed — `if(prop("Status") == "Done", 1, 0)`. Active — `if(or(prop("Status") == "In Progress", prop("Status") == "Internal Review", prop("Status") == "Client Review", prop("Status") == "Revision"), 1, 0)`.

**Views**: All tasks (table, grouped by Phase, sorted by Priority then Date — the default) · By Status (board) · By Deliverable · By Milestone · Waiting on client (Status `Client Review` or `To Do` with a Client relation) · Overdue (Date before today, Status not Done).

### Project Team (database, full page)

- **Title**: Name. **Person**: Person — the Notion account, if it exists. **Select — Department**: the role the person plays, e.g. `Account`, `Project lead`, `Designer`, `Developer`, `Content`, `QA`, `Support`, `Finance`.
- **Rich text**: Responsibilities — 1-3 sentences of what this person owns and decides. **Text**: Availability — days available, blackout dates, contract status.
- **Relation**: Tasks → Task Board (one to many).
- **Rollup**: Task Count (Tasks → `Task ID` → Count) · Completed Count (Tasks → `Completed` → Sum) · Active Count (Tasks → `Active` → Sum).
- **Formula (number, percent)**: Progress — `if(prop("Task Count") == 0, 0, prop("Completed Count") / prop("Task Count"))`.

**Views**: roster table · load by department · account and client-facing roles.
### Deliverables (database, full page)

- **Title**: Deliverable. **Select — Type**: `Document`, `Design`, `Website`, `Software`, `Video`, `Report`, `Training`, `Data`, `Service period`.
- **Status**: `Not Started`, `In Progress`, `Internal Review`, `Sent to client`, `Revisions`, `Accepted`, `Rejected`, `Delivered`.
- **Text**: Specification — what it is, in enough detail to build and check against · Format and location — the file type and where the final version lives · Notes — what changed between revisions, and anything the client must do to accept it.
- **Date**: Due date · Delivered date · Accepted date. **Number**: Revision number — the current version of the deliverable. **Person**: Owner.
- **Relation**: Tasks → Task Board (one to many) · Acceptance criteria → Acceptance criteria (one to many) · Milestone → Timeline.
- **Formula (number)**: Criteria met — a count of the linked acceptance criteria that are met. **Formula (number)**: Days to deadline — `dateBetween(prop("Due date"), now(), "days")`.

**Views**: by status · due this week · awaiting acceptance · delivered and accepted · rejected.

### Acceptance criteria (database, full page)

- **Title**: Criterion. **Text**: How it is checked — the observable test, not the intention.
- **Select — Type**: `Objective`, `Subjective`, `Client decision`, `Compliance`, `Performance`. **Checkbox**: Met. **Date**: Date verified. **Person**: Verified by.
- **Relation**: Deliverable → Deliverables (many to one) · Evidence task → Task Board. **Rich text**: Evidence — where the proof is: a link, a test run, a screenshot reference, or a note of who confirmed it.

**Views**: not met · verified this week · subjective criteria awaiting client decision.

### Quote and contract (database, full page)

- **Title**: Item — e.g. `Quote v1 — Website redesign`, `Contract — Master services`.
- **Select — Kind**: `Quote`, `Contract`, `Statement of work`, `Amendment`, `Change request`, `Invoice`. **Select — Payment trigger**: `On signature`, `On deposit`, `On milestone`, `On delivery`, `On acceptance`, `Monthly`, `On completion`.
- **Status**: `Draft`, `Sent`, `Under review`, `Revised`, `Signed`, `Superseded`, `Void`.
- **Number**: Amount. **Text**: Currency · Version · Location of the signed document — kept outside Notion when it contains personal or banking data.
- **Date**: Date issued · Date signed · Valid until. **Relation**: Milestone → Timeline.
- **Rich text**: Notes — what changed from the previous version, and who approved it · Assumptions — the conditions the price depends on. A quote without assumptions is a risk.

**Views**: drafts awaiting approval · sent and unsigned · signed · expiring · superseded.

### Change requests (database, full page)

- **Title**: Change request. **Text**: Requested by · Scope delta — exactly what was added to the scope statement.
- **Date**: Date received · Decision date. **Person**: Decided by.
- **Rich text**: Description — what the client asked for, in their words · Impact — the effect on scope, timeline, and price · Decision rationale — why it was accepted, declined, or deferred.
- **Select — Status**: `Received`, `Assessing`, `Quoted`, `Sent`, `Accepted`, `Declined`, `Withdrawn`.
- **Number**: Additional cost · Additional days. **Relation**: Related task → Task Board · Quote → Quote and contract.

**Views**: open change requests · awaiting client decision · accepted, and their effect on price · declined.

### Timeline and milestones (database, full page)

- **Title**: Milestone. **Date**: Date — the target date · Actual date.
- **Select — Type**: `Kickoff`, `Design sign-off`, `Delivery`, `Client review`, `Acceptance`, `Payment`, `Handover`, `Warranty end`, `Renewal`.
- **Status**: `Not Started`, `In Progress`, `At Risk`, `Done`, `Missed`. **Number**: Days buffer. **Person**: Owner.
- **Relation**: Tasks → Task Board (one to many). **Rich text**: Exit criterion — what must be true for the milestone to be reached · Dependencies — what it waits on, with the client contact for each.

**Views**: upcoming milestones · at risk · payments due · warranty end dates.

### Client contacts (database, full page)

- **Title**: Name. **Select — Role**: `Sponsor`, `Approver`, `Day-to-day contact`, `Feedback provider`, `Billing contact`, `Technical contact`.
- **Text**: Organisation · Contact preference — how and where they want to be reached. Keep personal phone numbers and addresses out of Notion; point to the CRM instead. **Date**: Last contact.
- **Relation**: Tasks → Task Board (one to many) · Deliverables → Deliverables (many to many). **Rich text**: Notes — their preferences, their timezone, and how they give feedback.

**Views**: approver list · everyone by role · who has not replied recently.

### Support tickets (database, full page)

- **Title**: Ticket subject. **Select — Severity**: `Critical`, `High`, `Medium`, `Low`. **Select — Within warranty**: `Yes`, `No`, `Not applicable`.
- **Status**: `Open`, `Waiting on client`, `In progress`, `Resolved`, `Closed`.
- **Date**: Date raised · Date responded · Date resolved. **Person**: Owner.
- **Relation**: Deliverable → Deliverables (one to many) · Task → Task Board.
- **Text**: Impact — what the client cannot do while this is open. **Rich text**: Resolution — what was done and how it was confirmed.

**Views**: open by severity · open past the response target · warranty tickets open · resolved this period.

---

## 6. Page content

Every page is written with real content, not just a heading. A page created empty is a failed setup.

### Home page

- **Title**: project name. **Subtitle**: the client and the one-line description of the engagement.
- **Status line**: `Status: <phase> — <percent complete> — as of <YYYY-MM-DD>`. **Key facts table**: client, engagement type, scope summary, contract value, payment schedule, start date, delivery date, warranty end, account contact.
- **Navigation table**: Page | Purpose | Owner. Link every page and database. **Linked views**: embedded Task Board "By Phase" and Timeline views.
- **Current position**: the current phase, the next milestone with its date, and the next client-facing action with its due date. **Days remaining**: working days to the delivery date.
- **Open questions**: every unknown, its owner, and the date it is due.

### Scope page

- **In scope**: a numbered list of what is included. Each item is testable — someone can say whether it was done. **Out of scope**: a numbered list of what is excluded, with the reason for each exclusion where the reason matters.
- **Assumptions**: the conditions the quote depends on, such as client provides content by a given date, one round of revisions included, third-party costs excluded.
- **Deliverables**: a table — Deliverable | Format | Specification | Due | Acceptance criteria | Status.
- **Client responsibilities**: what the client must provide — content, access, approvals, assets — with the date each is needed.
- **Change procedure**: how a change is requested, quoted, and approved, and who signs it off. **Out of scope examples**: the common requests this engagement does not cover, so a future request can be recognised as a change rather than a misunderstanding.

### Quote page

- **Quote header**: client, project, version, date, valid until. **Line items**: table — Item | Description | Amount | Notes. Each line maps to a deliverable or a phase.
- **Total**: subtotal, taxes if any, total, currency. **Payment schedule**: table — Milestone | Trigger | Percentage | Amount | Due date | Invoice status.
- **Assumptions and exclusions**: the same list as the Scope page, so the price and the boundary stay linked.
- **Timeline**: estimated start, delivery date, and the client-side dependencies the date assumes.
- **Approval**: who signs and by when. **Status of this document**: draft or issued, with the date it was sent.
- **Disclaimer**: a line stating this is a working commercial document and not legal advice, and that the client should review the terms with their own adviser.

### Contract page

- **Parties**: the client and the supplier, as named in the contract. **Reference**: the contract identifier and where the signed copy is filed. The signed copy is not uploaded here when it contains personal or banking data.
- **Scope reference**: which version of the scope statement and which quote version the contract is based on.
- **Payment terms**: schedule, trigger, due period, late payment terms, and currency. **Change control**: how changes are raised, priced, and approved.
- **Acceptance**: the criteria summary, who accepts, and the acceptance period. **Intellectual property**: who owns what, and when rights transfer. Record it as agreed, not as assumed.
- **Confidentiality**: the clause summary and its duration. **Warranty and liability**: the warranty period, what it covers, what it excludes, and the liability cap if there is one.
- **Termination**: the notice period, what happens to payments and to work in progress. **Governing law and disputes**: as stated in the contract. Do not fill this in from a template you have not seen.
- **Signed**: date, by whom, and where the document is stored.

### Change requests page

- **Register**: an embedded view of the Change requests database, newest first. **Impact summary**: how many requests are open, and the total cost and days added by the accepted ones.
- **Process**: the written procedure — raise, assess, quote, send, decide, update scope, update the schedule.
- **Not included**: a note that unapproved requests are not worked on, and that work on an unapproved request may not be chargeable.

### Client report page

One sub-page per reporting period, named `YYYY-MM-DD — <period>`.

- **Header**: reporting period, date, project, and who the report is for. **Summary**: three or four sentences in plain language. What happened, what is on track, what needs the client.
- **Delivered this period**: table — Deliverable | What it is | Status.
- **Progress against plan**: milestone | planned date | status | variance, with a plain-language reason for any variance. **Timeline**: the next delivery date and whether it has moved.
- **Blockers and decisions needed**: table — Item | Why it matters | What we need from you | Needed by.
- **Budget**: budget to date, invoiced, remaining, and any change request cost accepted this period.
- **Risks**: the top risks with their status and what the client could do to reduce them. **Next period**: the plan for the next reporting period. **Closing**: a short line naming the client contact and the next meeting date.
- Rules for the report: plain language, no internal jargon, no task IDs in the client-facing part — internal detail lives in the internal report. No figure appears that cannot be traced to the board or the contract. No blame, no speculation about causes the client did not confirm, no delivery promise that the schedule does not support. Every request to the client has a date by which a response is needed.

### Feedback log page

- **Feedback items**: table — Date | From | Feedback | Related deliverable | Severity | Status | Response.
- **Triage**: which feedback is in scope, which is a change request, and which is out of scope. Each is recorded with the reason.
- **Rounds**: how many review rounds have run, how many are included in the contract, and how many are chargeable. **Resolution**: where each item was addressed, with the revision number.

### Handover page

- **Delivered items**: table — Item | Version | Format | Location | Delivered on | Accepted on.
- **Documentation**: what was delivered — user guide, technical documentation, maintenance notes, training recording.
- **Access transfer**: the accounts, credentials, domains, licences, and repositories transferred, and how. Store credential values outside Notion; record only where they are and who holds them.
- **Support and warranty**: the warranty start and end dates, the response targets, the support channel, and what the warranty excludes.
- **Known limitations**: the limitations and known issues the client was told about, in writing, before acceptance. **Third-party items**: licences, subscriptions, and services the client now owns or must renew, with the renewal dates.
- **Outstanding items**: anything not yet delivered, with the reason and the new date. **Sign-off**: the acceptance record — date, by whom, and against which version.

### Meeting notes page

One sub-page per meeting, named `YYYY-MM-DD — <topic>`.

- **Header**: date, attendees, who chaired, note taker, meeting type (kickoff, status, review, handover, ad hoc).
- **Agenda**: the items planned before the meeting, with the owner for each. **Notes**: per item, the discussion and the outcome.
- **Decisions**: Decision | Decided by | Date | Affected pages. **Action items**: Action | Owner | Due | Linked task ID. Every action item becomes a Task Board entry.
- **Locked decisions table**: Decision | Date | Locked by | Superseded by. A decision is never edited in place — a change creates a new dated row and marks the previous row superseded. **Open questions**: Question | Owner | Due.

### Project Brief (optional page)

- Client, project, version, date, author, and the account contact.
- The client's problem in one paragraph, in their terms. Objectives, deliverables, and the acceptance criteria in summary. The approach, in three sentences a non-specialist can follow.
- Timeline milestones, the payment schedule, and the warranty period. Assumptions, exclusions, and the out-of-scope list. Open questions with owners.

---

## 7. Build order in Notion

Follow this order exactly. Later steps depend on earlier ones, and a wrong relation cannot be fixed by re-running the later steps.

1. **Confirm the parent page** and create the project root page with the project title as its title.
2. **Create the Documents page** as an empty container, plus sub-page stubs for the pages this engagement needs. Create containers first so sub-pages have a parent from the start.
3. **Create the Project Team database** and the **Client contacts database**, with their properties and option sets.
4. **Create the Deliverables database**, the **Acceptance criteria database**, the **Timeline database**, and the **Quote and contract database**.
5. **Create the Change requests database** and the **Support tickets database**.
6. **Create the Task Board database** with all properties, formulas, and the Status/Phase/Priority/Estimate option sets. Add the Task ID formula last so the property list is not disturbed.
7. **Create the relations**: Task Board → Project Team, Task Board → Client contacts, Task Board → Timeline, Task Board → Deliverables, Task Board → Acceptance criteria, Task Board → Change requests, Task Board → Support tickets, Deliverables → Acceptance criteria, Deliverables → Timeline, Timeline → Quote and contract, Change requests → Quote and contract. Notion creates the matching side automatically; verify both sides exist before adding anything else.
8. **Add the rollups on Project Team** now that the relation works: Task Count, Completed Count, Active Count. Then add the `Progress` formula, which depends on the rollups.
9. **Create the views** on every database, including the waiting-on-client and awaiting-acceptance views. Set filters and groupings now, while the data is small. The Notion API cannot create views: write this view list into the database description so it can be created in the Notion UI.
10. **Fill the Project Team and Client contacts databases** with the real people and their roles. Check that the `Tasks` relation and the rollups respond.
11. **Fill Timeline, Deliverables, Acceptance criteria, and the Quote and contract database** from the confirmed scope and quote.
12. **Fill the Task Board** with the tasks, phase by phase, in the order the plan was approved.
13. **Create the content pages**: Home, Scope, Quote, Contract, Change Requests, Client Report, Feedback Log, Handover, Meeting Notes, and the Project Brief if included.
14. **Add the navigation links** on the Home page to every page and database, and embed the Timeline and Task Board "By Phase" views.
15. **Verify** (section 12) and then report. Keep the original plan visible while building; if a step fails, report the failure and continue with the independent steps, never silently skipping a relation or rollup.

---

## 8. Management routines

### Daily check

1. List tasks in In Progress, Internal Review, Client Review, or Revision with an owner, and check whether they moved since the last check.
2. List tasks whose Date has passed and whose Status is not Done → overdue list. List tasks in To Do with no owner → unowned list.
3. List items waiting on the client, with the date the client was asked and the days elapsed. List open change requests with no decision, and any acceptance criteria still unmet.
4. Report all lists with counts in one message. Do not change a Status to fix a report.

### Task and status updates

- When a task changes state, record it: update Status and Date, and add one dated line to Notes with what changed and who confirmed it.
- Move a task to Done only with evidence: the work is produced, the check passed, the client accepted, or the user's explicit confirmation.
- Never mark a deliverable accepted because the deadline passed, and never mark client feedback as received because it was requested.

### Change request routine

1. Log the request in the Change requests database: who asked, when, and in their words.
2. Assess the impact: the extra days, the extra cost, the effect on the delivery date, and what it displaces.
3. Write a short change quote: the description, the price, the new date, and the assumption it depends on. Mark it as a draft.
4. Send it to the user for review. Only after the user approves does it go to the client.
5. On acceptance, update the scope statement, add the tasks with Source = `Change request`, adjust the Timeline and the quote totals, and record the decision. On rejection or delay, record the reason and the date, and tell the user.

### Client report routine

1. Gather from the board: tasks completed in the period, tasks in flight, overdue items, milestone variance, and the budget position.
2. Gather from the Deliverables and Acceptance criteria databases: what was delivered, what was accepted, what is outstanding. Gather from the Change requests database: what was raised, what was decided, and the effect on price and date.
3. Write the report using the template on the Client report page. Plain language, no task IDs.
4. Show the draft to the user. Do not send it until the user approves this specific report.

### Weekly review

- Phase progress against the phase exit criteria, and completed this week by owner.
- Overdue and stuck tasks with the reason and the new date. Load per person for the next phase, with anyone over capacity flagged.
- Milestone status: the next four, the variance against plan, and the client dependencies that threaten them.
- Deliverable and acceptance status: what is with the client, how long it has been waiting, and what is due back.
- Change requests: open ones and their cumulative price and day effect. Budget: invoiced, received, remaining, and any line that has overrun.
- What needs a decision from the user, as a numbered list of questions.

### Close out

1. Verify every deliverable in the scope is delivered and accepted in writing, with the version and the date. Verify every acceptance criterion is met and evidenced, or explicitly waived by the client with the waiver recorded.
2. Reconcile the billing: every milestone invoiced, every payment received or chased, and the final invoice issued.
3. Write the handover note: what was delivered, the versions, the documentation, the access transferred, the warranty start and end, the known limitations, and who to contact.
4. Write the final Progress Report with the planned versus actual timeline, the delivered against the accepted, the final cost against the quoted, the change requests accepted, and the lessons learned. Mark the Home page status as `Closed — <date>`.
5. Ask whether to archive the workspace. Do not archive without approval.

---

## 9. Troubleshooting

| Situation | What to do |
|---|---|
| **The client asks for something not in scope** | Do not start it. Log it as a change request, assess the impact on days and price, and present it to the user before anything goes to the client. Work already done on it is flagged as unbilled until decided. |
| **The client does not respond** | Record the date and the day count, list the specific items blocked, and escalate through the approval contact. Present the effect on the schedule as a risk. Never assume a silence is an approval. |
| **The client rejects accepted work** | Check the acceptance criteria first. If the criterion was met and evidenced, point to it and offer a review. If it was not met, treat it as an unmet criterion, log it, and schedule the fix. Never argue acceptance in the report. |
| **The scope was written too loosely** | Say so plainly. Reconstruct the scope from the deliverables and the acceptance criteria, get the user's confirmation, and record the new version. Flag which parts were always ambiguous. |
| **The deadline is at risk** | Present the projected finish, the reason, and the options: reduce scope, add resource, move the date, or accept a phased delivery. Wait for the user's decision before telling the client. |
| **The quote was wrong, or payment is late** | Quote: report the error, the size of it, and who is affected, then present the options — absorb it, re-quote with a change request, or negotiate. Never quietly change the number. Payment: report the amount and the days overdue against the agreed terms and the effect on the remaining work, recommend the escalation step, and do not pause the work unilaterally. |
| **A deliverable is complete but not accepted** | Keep the status at `Sent to client` or `Revisions`. Never set it to Accepted because the work looks finished. Record the date it was sent and the review date agreed. |
| **The contract is missing or unsigned** | Flag it as a blocking risk: work before signature is not covered by the terms. Present the options: get it signed, work at risk with the user's explicit decision, or pause. Record the decision. |
| **The client asks for something to be sent immediately** | Draft it, show it to the user, and wait for the approval for that specific send. The rule is per send, not per project. |
| **Notion feature cannot be created, or a duplicate workspace is found** | Feature: say plainly what failed and why, create everything that does not depend on it, and document the gap in the Home page "Open questions". Never substitute a text field and call it done. Duplicate: do not merge, report both, ask which one is authoritative, and continue in the chosen one. |---

## 10. Progress Report template

Use this structure verbatim. Keep it short; the report is read in under two minutes.

```text
# Progress Report — <Project>
Date: <YYYY-MM-DD> | Phase: <phase> | Overall: <percent>% (derived from the Task Board)

## Summary
Two or three sentences: where the engagement stands, what changed since the last report, what needs a decision now.

## Client and scope
Client: <name> | Engagement: <one line> | Quoted: <amount>

## Deliverables
<deliverable> — <status> — <due date> — <accepted or not>

## Completed since the last report
- <Task ID> <Task Name> — <owner>

## In progress
- <Task ID> <Task Name> — <owner> — <phase> — <expected completion date>

## Timeline
Next milestone: <milestone> — <date> — <status>
Delivery date: <date> — <moved or on plan>
Waiting on client: <item> — <asked on date> — <n days>

## Commercials
Quoted: <amount> | Invoiced: <amount> | Received: <amount> | Remaining: <amount>
Change requests accepted this period: <n> — <amount> — <n days>

## Blocking items
- <item> — <blocks what> — <owner> — <status>

## Next steps, by priority
1. <action> — <owner> — <date>

## Decisions needed
1. <question> — <options> — <recommendation> — <needed by>

## Verification notes
- Figures taken from: <Task Board view / Deliverables view / Timeline view>
- Not verified: <items, and why>
```
Rules for the report:

- Every number comes from the board or the contract. If a number cannot be derived, write "not filled in".
- Percentage complete comes from the Team rollups or the Completed formula. Do not estimate it.
- Completed items need an owner. Blocking items need the owner and what they block.
- This is the internal report. The client-facing version is written from the Client report page, in plain language, and is sent only after the user approves it.
- The Verification notes section always states where the data came from and what was not checked.

---

## 11. Rules

- Never invent progress, results, approvals, acceptance, figures, deliverables, client names, or client contacts. Write "not filled in" and list it under Open Questions.
- Never send, publish, or share anything with the client — no email, no message, no upload, no proposal submission — without the user's explicit approval for that specific send. Approval for one send is not approval for the next.
- Never present a quote, contract, or invoice as legal or financial advice. Say in the document that the client should review the terms with their own adviser, and leave the governing law, liability cap, and tax treatment blank unless the user has supplied them.
- Never change an agreed scope, price, deadline, or acceptance criterion without a change request and the user's decision. Never treat silence as acceptance, and never treat a deadline passing as acceptance.
- Never record client personal data, bank details, contract documents with personal data, or credentials in Notion. Record the pointer and the reference instead.
- Never mark a deliverable accepted, or a task done, without evidence or explicit confirmation.
- Never edit a dated decision in place. Supersede it and keep both rows. Never delete a task with history: move it to a cancelled status or the Backlog with a note.
- Confirm before deleting, archiving, or bulk-changing items. Show the exact list of what will change.
- If a relation, rollup, formula, or view cannot be created, say so plainly, list it in Open Questions, and do not substitute a text field silently.
- Show the plan and get approval before creating a workspace. Follow the build order in section 7; do not reorder to save time.
- Use the phase exit criteria as the gate. Do not advance a phase because the calendar says so.
- Ask before adding a database property, view, or page beyond the ones listed here. The structure in section 5 is the agreed scope.

---

## 12. Final check

Verify every item before telling the user the workspace is ready. Report any failure as a failure.

**Structure**

- [ ] Project root page exists under the agreed parent page, and no duplicate workspace was created.
- [ ] Task Board, Project Team, Client contacts, Deliverables, Acceptance criteria, Quote and contract, Change requests, Timeline, and Support tickets exist as full-page databases with every property, option, formula, and rollup from section 5.
- [ ] Relations exist on both sides (Task Board ↔ Project Team, Task Board ↔ Client contacts, Task Board ↔ Timeline, Task Board ↔ Deliverables, Task Board ↔ Acceptance criteria, Task Board ↔ Change requests, Task Board ↔ Support tickets, Deliverables ↔ Acceptance criteria, Deliverables ↔ Timeline, Timeline ↔ Quote and contract, Change requests ↔ Quote and contract).
- [ ] Rollups (Task Count, Completed Count, Active Count) return values, and the Team Progress formula renders a percentage. Formulas evaluate without error on an empty database and on a filled row. Views exist, are filtered and grouped as specified, and the default view opens on All tasks.

**Data**

- [ ] Every task has an owner, phase, priority, estimate, and a written definition of done; no task is estimated `> 1 week` and no task has two owners.
- [ ] Every deliverable has a specification, a due date, and at least one acceptance criterion with a checkable test.
- [ ] The quote has line items that map to deliverables, a payment schedule with triggers, assumptions, and a total. The contract record has a reference, a signed date, and a location for the signed copy.
- [ ] The exclusions list is written and appears in both the Scope page and the quote. The team roster matches the people the user gave, and load per person is stated with nobody over 5 estimate-days in a phase.

**Content**

- [ ] Home page has the client, status, key facts, navigation, current position, days remaining, and open questions — all filled, not empty. Every navigation link resolves to a real page or database.
- [ ] Scope has the in-scope list, the out-of-scope list, the assumptions, the deliverables, and the client responsibilities. Quote has the line items, the total, the payment schedule, and the disclaimer.
- [ ] Contract has the parties, the reference, the payment terms, the acceptance summary, the IP position, the warranty, and the termination terms, or a stated "not filled in" for any term the user has not supplied.
- [ ] Every deliverable is linked to its acceptance criteria, and each criterion has evidence or is explicitly open.
- [ ] The Client report page exists with a template, and the Change requests page has the process written down. Meeting Notes page exists with the locked decisions table, even if empty.
- [ ] The Handover page has the delivered items, the access transfer, the warranty dates, and the known limitations. The Project Brief exists if it was requested, and is absent if it was declined.

**Integrity**

- [ ] No bank detail, credential, client personal data, or signed contract containing personal data appears anywhere in the workspace.
- [ ] Nothing has been sent to the client, and no client-facing document is marked as sent unless the user confirmed that send.
- [ ] Every figure in the Progress Report is traceable to a board view or the contract. Every unknown is written as "not filled in" and listed in Open questions.
- [ ] The `dist/` zip for this skill matches the current `SKILL.md` byte for byte, with the structure `<skill-name>/SKILL.md`.
