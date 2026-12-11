![PM Skills](assets/banner.svg)

# PM Skills

Project manager skills that set up a project workspace in Notion and help you run it.

## Skills

| Command | For | Highlights |
|---|---|---|
| [`/proyek-it`](skills/proyek-it/SKILL.md) | Software, web, game, data/AI, IoT | Bug Tracker, Testing Plan, maintenance |
| [`/proyek-kreatif`](skills/proyek-kreatif/SKILL.md) | Design, content, campaign, event | Deliverables, revision log |
| [`/proyek-film`](skills/proyek-film/SKILL.md) | Film and video | Shoot schedule, shot list, budget |
| [`/proyek-riset`](skills/proyek-riset/SKILL.md) | Thesis, paper, grant | Literature, supervision log |
| [`/proyek-klien`](skills/proyek-klien/SKILL.md) | Freelance and client work | Quote, payment terms, handover |
| [`/proyek-umum`](skills/proyek-umum/SKILL.md) | Competition, business, study, other | Structure adapts to the project |

*Proyek* is Indonesian for "project".

## Workflow

![Workflow](assets/alur.svg)

## `/proyek-it` workspace

```mermaid
flowchart TD
    H[Home Page] --> T[(Project Team)]
    H --> K[(Task Board)]
    H --> B[(Bug Tracker)]
    H --> D[Documents]
    T <-- relation --> K
    D --> D1[Timeline]
    D --> D2[Testing Plan]
    D --> D3[Meeting Notes]
    D --> D4[Technical Docs]
    D -. optional .-> D5[Product Brief and SRS/SDS]
```

## Installation

Requires a connected Notion account.

**Claude (web or app)**

1. Enable **Code execution and file creation** in Settings > Capabilities.
2. Open **Customize > Skills**, click **+**, **Create skill**, then **Upload a skill**.
3. Upload the ZIP files from `dist/`, one per skill.

**Claude Code**

From the repository folder:

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

## Examples

```text
/proyek-it set up a workspace for a puzzle game, 2 people, 1 month
/proyek-klien website for a small business, two payment terms, 3 weeks
/proyek-riset turn today's supervision notes into tasks
```

## Repository layout

```text
pm-skills/
├── README.md
├── assets/    README images
├── skills/    skill sources
└── dist/      ZIPs ready to upload
```
