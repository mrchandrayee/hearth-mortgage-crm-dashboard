# Hearth — Mortgage CRM Dashboard

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/hearth-mortgage-crm-dashboard/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A responsive vanilla HTML/CSS/JavaScript recreation of the supplied 17.17-second screen recording (720 × 1280, 30 fps).

## Run
1. Extract `hearth-mortgage-crm-dashboard.zip`.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. No npm, build step or server is required.

Optional local server:
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000`.

## What the video shows

The product is branded **Hearth**. It is a mortgage loan officer / mortgage brokerage workspace. The design uses a warm ivory background, black vertical icon rail, white rounded cards, charcoal charts, muted olive/green status chips and orange-red primary actions.

### Dashboard — “Good morning, Elena”
Visible copy and figures:
- 7 closings this week, 21 documents waiting for review and 6 things on today's list.
- Pipeline volume: **$10.84M**, 26 open files.
- Funded this month: **$2,940,000**, +5.4% vs same days last month.
- New leads this week: **4**, 10 not contacted yet.
- Documents to review: **21**, 9 sent back to borrowers.
- Monthly production: **$43,340,000**, funded in 12 months · 94 loans · $478.9K commission.
- Monthly goal: **59% of $5M**, funded $2.94M, projected $5.06M, 13 days left.
- Today task list: Team stand-up; Send pre-qualification checklist; Pre-approval consultation; Request updated bank statements; Intro call; Follow up on the gift letter.
- Closings ahead: Sarah Reyes ($850K), Gavin Hughes ($260K), Simon Wallace ($330K), Jason Morales ($560K), David Jenkins ($500K).

### Pipeline
The video changes to a Pipeline kanban board. The readable stages include New, Pre-qualification, Processing, Underwriting and Clear to close. The project uses New, Pre-approval, Application, Processing, Underwriting and Clear to close as a practical stage set for the interactive demo. Borrower cards show borrower name, loan type, stage and amount. Cards can be dragged between columns.

### Documents
The video shows a Documents screen with a completion gauge, waiting/review counts, recent borrower files and actions. A selected borrower detail panel shows:
- Laura Griffin
- Conventional · $320K
- 2 of 6 approved
- To review: Bank statements, Photo ID, Pay stubs, Tax returns, Purchase agreement
- Waiting on borrower: additional requested documents
- Actions such as Approve, Send back, Upload for borrower and Remind

### Analytics
The final screen is Analytics. It shows summary metric cards, trend lines, lead activity heatmap and circular breakdown charts. Values are small in the source recording; the project uses clearly illustrative local demo values for the charts.

## Interactions implemented
- Sidebar navigation: Dashboard, Pipeline, Contacts, Documents, Tasks, Calendar, Reports, Analytics, Settings.
- Collapse/expand sidebar.
- Dashboard task checklist with completion toggles.
- Pipeline kanban with draggable borrower cards and search.
- Documents filter tabs and mark-as-received review action.
- Contacts search and open feedback.
- Add lead modal; newly added leads appear in the New pipeline column.
- Add task, new document request, calendar event and other contextual modal actions.
- Theme toggle, notifications and search prompt.

## Project files
- `index.html` — page shell, sidebar and modal
- `styles.css` — responsive warm CRM interface, cards, charts and kanban
- `app.js` — local demo data, page rendering and interactions
- `README.md` — run instructions and source-derived screen notes

## Accuracy notes
The video is a screen recording of the running product, not a code editor. It does not display the original HTML, CSS or JavaScript source. This is therefore a fresh, runnable frontend reconstruction based on the actual screens and readable on-screen content—not an exact extraction of the original repository. Some pipeline stage labels and Analytics values are not fully legible at this resolution and have been represented as demo content.

## Demo limitations
This frontend uses in-memory sample data. It has no real borrower records, CRM backend, authentication, loan origination system integration, credit bureau connection, document storage, email/SMS delivery, calendar sync, compliance workflows or payment integration. Refreshing the page resets changes. Do not enter real borrower or financial information.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
