# My personal workflow: one plain-text source of truth per thing I track

**Saad Mir** · EE student, University of Waterloo · Submission for WindBorne's Electrical Engineering Intern (Sourcing/Manufacturing) role

## The idea

I only trust a system if I can open the data without the app. So everything I track lives in a plain file or a sheet I own, and small tools sit on top to add reminders, charts, and sync. If a tool breaks, the data is still readable.

## My setup

```mermaid
flowchart LR
    A[Habits: one Markdown file] -->|Obsidian Sync| B[Phone and laptop]
    A --> C[Python parser and stats engine]
    C --> D[Flask API]
    D --> E[React dashboard: streaks, heatmaps]
    F[Workouts: Google Sheet] <-->|two-way sync| G[Web app on iPhone]
    G -->|offline queue| F
    H[Toggl time tracking] --> I[Python background nudge: reminders]
    J[Home Linux server + Tailscale] --> K[Docker services]
```

**Habits (Habitcore).** A single Markdown file is the source of truth, synced across devices with Obsidian. A Python library parses it, a Flask API serves it, and a React dashboard shows streaks, completion rates, and heatmaps. Writes are atomic and checked with a content hash, so two devices syncing at once never overwrite each other. When I moved off another habit app, I checked my scores against its exported numbers for all 9 habits (237 days) to be sure the migration was correct.

**Workouts (Lift Log).** A Google Sheet is the source of truth and a small web app is the front end on my phone. I moved 7,741 sets from two older apps, fixed mixed kg/lb units and inconsistent exercise names, and flagged likely typos instead of deleting them. Sets logged offline queue on the device and sync when I'm back online. A slow load turned out to be about 7,700 repeated time-zone lookups, one per row. Cutting them to one fixed it.

**Deadlines and time.** A small Python background tool watches my Toggl time tracking and nudges me when I've drifted. Anything with a date goes in my calendar with a reminder. I don't trust my memory for follow-ups.

**Infrastructure.** A home Linux server runs my services in Docker, reachable over Tailscale, so I can check on things from anywhere.

## Why this suits sourcing work

Tracking orders is the same problem as tracking habits: many small items, each with a date, a status, and someone to follow up with.

- **One list that is always correct.** Each order would have a status, an expected date, and the next follow-up.
- **A daily "who do I chase today" view.** Like my streak dashboard, but sorted by how late the shipment is.
- **Spend and delivery forecast.** A simple chart of committed cost and expected payment dates, so Finance can see what is coming.
- **Flag, don't delete.** Odd data gets marked for a human to check instead of silently fixed.

I'd also use an LLM to draft supplier follow-ups and to summarize long email threads. I already use one at my co-op to turn thousands of log lines into a ranked report.

## Links

- GitHub: https://github.com/saad1089
- Contact: s7mir@uwaterloo.ca
