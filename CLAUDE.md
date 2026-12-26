# KarakChai (کڑک چائے)

A personal, single-file web app for tracking jobs, PhDs, fellowships, internships and startup programs, with self-paced upskilling on the side.
Live: https://ushnaverse.github.io/Karak-Chai/

## Purpose
A calm, forgiving, dhaba-inspired workspace that:
- makes it easy to add and review opportunities
- keeps hard deadlines separate from self-paced learning
- celebrates small wins, with no clutter or "overdue" guilt

## Rules
- Keep everything in one self-contained `index.html` unless I ask to split it.
- No backend. Data stays in localStorage.
- Preserve exact original URLs. Never replace them with generic domains.
- Keep edits focused, minimal and easy to test locally.
- Don't rename storage keys or change saved data formats without a migration that keeps existing data.
- Keep the UI warm, dhaba-styled, low-overwhelm and anti-slop.
- Never put personal details, CV text or API keys in this repo.

## Tech
- HTML, Tailwind CSS and Google Fonts via CDN, custom CSS, vanilla JS
- GitHub Pages, from the root of `main`
- localStorage keys: `karakchai_applications_v1`, `karakchai_upskill_v1`, `karakchai_theme`, `karakchai_gcal_embed`

## Look
Terracotta, brass, cardamom and parchment, truck-art trim, dark and light modes.

## Features
- **Applications:** URL/text smart parser. Tabs: All, Job, PhD, Startup, Fellowship, Internship. Statuses: Draft, Applied, Interview, Offer, Rejected, with chai subtitles (Draft is stored as `Saved`). Menu (table) and Tray (card) views, original links (↗), CSV export. Recipe Book drawer with document checklists and auto-saving notes.
- **Skill Tapri:** self-paced tracks with small checkboxes, progress bars and a URL-based track builder. Preloaded with Claude Free AI Skills and Forward Deployed Program. Never mixed with hard deadlines.
- **Calendar:** hard deadlines, with a per-item On Calendar/Off toggle (saved as `calendarSync`; it does not yet affect exports or links), shown apart from self-paced courses. `.ics` export with 2-day and 1-day alerts, Google Calendar add links, optional embed.
- **LinkedIn import:** paste parser, plus a bookmarklet backup.

## Before you finish
Check that existing saved data still loads, both themes work, and links are unchanged. Tell me what to click to test it.
