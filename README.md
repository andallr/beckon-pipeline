# Beckon Pipeline

A minimal executive search CRM built for Beckon Recruiting. Tracks active searches (client engagements at colleges and universities), manages candidates through a hiring pipeline, and calculates estimated placement fees — all in a single HTML file with no server required.

Built for Randall Sansom to replace mental tracking of VP, AVP, Dean, and Director-level placements.

## How to Open

```bash
open ~/Documents/Ai\ projects/Beckon/beckon-pipeline/index.html
```

Or just double-click `index.html` in Finder. No install, no build step, no server.

All data is stored in your browser's `localStorage` — it persists across refreshes and stays on your machine.

---

## What's Inside

| Feature | Notes |
|---|---|
| **Searches** | Track client engagements: school, role, level, comp range, status |
| **Fee Calculator** | Auto-calculates 25% of midpoint comp as estimated placement fee |
| **Candidates** | Track name, title, institution, target roles, stage, linked search |
| **Stage Updates** | Update candidate stage with a single dropdown click |
| **Pipeline Kanban** | Visual board: Sourced → Screened → Submitted → Interviewing → Placed |
| **Dashboard** | Summary cards: active searches, pipeline count, fee potential, placed this month |
| **Clear All Data** | Double-confirmed reset button in sidebar footer |

---

## V2 Ideas

1. **Cloud sync** — Sync via Cloudflare KV or a simple backend so data isn't locked to one browser/machine
2. **Slack notifications** — Alert Randall in #proj-beckon when a candidate hits Interviewing or Placed
3. **Email templates** — Pre-filled outreach templates per stage (e.g. "Candidate submission to client")
4. **Activity log** — Timestamped notes per candidate and search (calls, emails, status changes)
5. **Duplicate detection** — Flag when the same candidate name or institution appears more than once
6. **CSV export** — One-click export of searches or candidates for client reporting
7. **Search timeline** — Show days elapsed per search from open date; flag searches stalling past 90 days
8. **Client portal** — Read-only shareable link showing pipeline status for a specific search

---

## Tech Stack

- Pure HTML + CSS + vanilla JavaScript
- No frameworks, no build step, no dependencies (fonts load from Google Fonts if online)
- `localStorage` for all persistence

---

*Built by Claude (Beckon Recruiting AI) · Feb 2026*
