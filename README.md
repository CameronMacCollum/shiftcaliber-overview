# ShiftCaliber

**A restaurant operations platform for running shifts, coaching leaders and tracking what gets done.**

ShiftCaliber replaces paper checklists, scattered forms and spreadsheets with one app. Team members complete station checks on approved devices, shift leaders run the shift and submit the shift report, and directors see where standards are slipping so they can coach. It's been piloting live at Chick-fil-A Poway since December 2026.

🔗 [shiftcaliber.com](https://shiftcaliber.com)

> The source code is private because ShiftCaliber is being developed as a commercial product. This repository is an overview of what it does and how it's built. I'm happy to walk through the code in an interview.

---

---|
| ![Leader workspace](images/leader-workspace.png) | ![Team sign-in](images/team-sign-in.png) |

| Slack shift report | Evaluation results |
|---|---|
| ![Slack shift report](images/slack-report.png) | ![Evaluation results](images/evaluation-results.png) |

---

## Screenshots

| Current shift (leader workspace) | Team sign-in |
|---|---|
| ![Current shift](images/current-shift.png) | ![Team sign-in](images/team-sign-in.png) |

| Slack shift report | Development results |
|---|---|
| ![Slack shift report](images/slack-report.png) | ![Development results](images/development-results.png) |

<sub>Team member names are blurred for privacy.</sub>

---

## Features

- **Shift operations:** departments, stations, checklists, cleaning chores and shift reports, all configured per restaurant
- **Team sign-in:** team members tap their name and enter a PIN on an operator-approved device; leaders sign in separately with role-based access
- **Slack shift reports:** each finished shift posts a structured report to the department's Slack channel
- **Development programs:** admins assign evaluations to leaders on a schedule, with weighted or auto-fail standards, deadline reminders and live results
- **Coaching insights:** admin-only breakdowns of which standards are being missed and by whom, so directors can coach the right leader
- **Waste tracking:** per-shift waste logs by product, comparing leaders by average per shift
- **Record retention:** scheduled archiving of shift history to Google Drive, with a recoverable Trash
- **English and Spanish** throughout, including translation of team members' written answers
- **Guided setup:** a starter pack and setup guide so a new restaurant can run its first shift without configuring everything

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["React + TypeScript (Vite)"]
        K[Kiosk on approved devices]
        L[Leader workspace]
        A[Admin settings]
    end

    subgraph Supabase
        Auth[Auth]
        DB[(PostgreSQL<br/>row-level security)]
        EF[Edge Functions]
    end

    K --> Auth
    L --> Auth
    A --> Auth
    Auth --> DB
    K --> DB
    L --> DB
    A --> DB
    L --> EF
    EF --> DB
    EF --> Slack[Slack API]
    EF --> Drive[Google Drive API]
    EF --> Tr[Translation]
```

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS and shadcn/ui, deployed on Cloudflare Pages
- **Backend:** Supabase: PostgreSQL, Auth and Deno Edge Functions
- **Integrations:** Slack (OAuth + shift report delivery), Google Drive (OAuth + archives and Sheets exports)

---

## Engineering highlights

- **Multi-tenant by design.** Organizations, locations and departments are first-class in the schema. Row-level security is on every one of ~90 tables, so a restaurant can only ever see its own data. A guard in the migrations fails if any location-specific id or branch is ever reintroduced.
- **Safe database changes.** Every schema change is a numbered SQL migration with a matching rollback (110+ so far). Migrations are tested by replaying the full chain in PGlite before they're applied to production.
- **Background jobs.** Edge Functions handle Slack and Drive OAuth, queued Slack report delivery, scheduled shift archives, retention cleanup with verification, and translation.
- **Access control for real workplaces.** Team members can only do shift work on approved devices, and leaders and admins get scoped permissions. This also helps the restaurant follow California rules on off-the-clock work.
- **Localization enforced by tests.** All UI text lives in English and Spanish catalogs, and tests fail on hard-coded JSX text.

---

## History

ShiftCaliber started as an AppSheet + Google Apps Script prototype ([Shift Automation System](https://github.com/CameronMacCollum/Shift-Automation-System)) that posted shift reports to Slack. That version proved the workflow but hit the limits of Sheets as a database, so I rebuilt it as a full-stack app starting in July 2026.

---

## Author

**Cameron MacCollum**: [LinkedIn](https://linkedin.com/in/cameronmacc) · maccollumcameron@gmail.com
