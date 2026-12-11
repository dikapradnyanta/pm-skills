<p align="center">
  <img src="assets/banner.svg" alt="PM Skills" width="100%">
</p>

<h1 align="center">PM Skills</h1>

<p align="center"><em>You bring the project. It brings the board, the timeline, and the follow-up.</em></p>

<p align="center">
  <a href="https://github.com/dikapradnyanta/pm-skills/stargazers"><img src="https://img.shields.io/github/stars/dikapradnyanta/pm-skills?style=flat-square&color=111111" alt="Stars"></a>
  <a href="https://github.com/dikapradnyanta/pm-skills/graphs/contributors"><img src="https://img.shields.io/github/contributors/dikapradnyanta/pm-skills?style=flat-square&color=111111" alt="Contributors"></a>
  <a href="https://github.com/dikapradnyanta/pm-skills/commits"><img src="https://img.shields.io/github/last-commit/dikapradnyanta/pm-skills?style=flat-square&color=111111" alt="Last commit"></a>
  <img src="https://img.shields.io/badge/skills-6-111111?style=flat-square" alt="6 skills">
  <img src="https://img.shields.io/badge/works%20with-Notion-111111?style=flat-square&logo=notion" alt="Works with Notion">
</p>

<p align="center">
  <a href="#skills">Skills</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#examples">Examples</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contributors">Contributors</a>
</p>

---

Starting a project usually means an empty page, a half-made task list, and notes scattered across chats. **PM Skills** turns that into a Notion workspace with a team, a task board, a timeline, and rules for keeping them honest.

## Before / after

| Without | With PM Skills |
|---|---|
| "Make me a task list" gives a flat list | Tasks have an owner, phase, priority, and date |
| Setup starts on guesses | It asks what is missing, then shows the plan for approval |
| Progress is whatever someone remembers | Progress reports come from the board |
| One template for every project | Six skills for six kinds of work |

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

## How it works

<p align="center">
  <img src="assets/alur.svg" alt="Command, interview, approval, workspace, manage" width="100%">
</p>

<details>
<summary><b>What the <code>/proyek-it</code> workspace looks like</b></summary>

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

</details>

## Installation

Requires a connected Notion account.

### Claude (web or app)

1. Enable **Code execution and file creation** in Settings > Capabilities.
2. Open **Customize > Skills**, click **+**, **Create skill**, then **Upload a skill**.
3. Upload the ZIP files from [`dist/`](dist), one per skill.

### Claude Code

```bash
git clone https://github.com/dikapradnyanta/pm-skills.git
mkdir -p ~/.claude/skills
cp -r pm-skills/skills/* ~/.claude/skills/
```

## Examples

```text
/proyek-it set up a workspace for a puzzle game, 2 people, 1 month
/proyek-klien website for a small business, two payment terms, 3 weeks
/proyek-riset turn today's supervision notes into tasks
```

## FAQ

**Do I need all six?** No. Install only the ones you use.

**Can it manage a workspace I already have?** Yes. It is told to work in the existing one instead of creating a duplicate.

**Will it change things without asking?** The skills instruct it to show the plan before setup and to confirm before deleting or bulk-changing items.

## Repository layout

```text
pm-skills/
├── README.md
├── assets/    README images
├── skills/    skill sources
└── dist/      ZIPs ready to upload
```

## Contributing

Ideas and fixes are welcome. Fork the repository, edit the `SKILL.md` you want to improve, and open a pull request.

## Author

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/dikapradnyanta">
        <img src="https://github.com/dikapradnyanta.png" width="100" alt="Dika Pradnyanta"><br>
        <b>Dika Pradnyanta</b>
      </a><br>
      <sub>Creator &amp; maintainer</sub>
    </td>
  </tr>
</table>

## Contributors

<a href="https://github.com/dikapradnyanta/pm-skills/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=dikapradnyanta/pm-skills" alt="Contributors">
</a>

## Star history

<a href="https://star-history.com/#dikapradnyanta/pm-skills&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dikapradnyanta/pm-skills&type=Date&theme=dark">
    <img src="https://api.star-history.com/svg?repos=dikapradnyanta/pm-skills&type=Date" alt="Star history chart">
  </picture>
</a>
