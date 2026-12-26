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
- localStorage keys: `karakchai_applications_v1`, `karakchai_upskill_v1`, `karakchai_theme`, `karakchai_gcal_embed`, `karakchai_reader` (`on` once Jina Reader is allowed). A list that can't be parsed is copied to `<key>_unreadable` before a fresh one is written.

## Look
A painted dhaba signboard: deep cardamom header, brass lettering, truck-art trim, parchment page, terracotta buttons. Fonts are Rozha One (headings), Hind (text) and Noto Nastaliq Urdu. The list reads like a dhaba menu with dotted leaders; Tray cards are torn order slips; statuses are chai glasses that fill up.
- Every colour is a CSS variable at the top of `<style>`, listed once for light and once for dark. Use `text-ink`, `text-soft`, `bg-surface` and so on, never fixed colours, so dark mode keeps working.
- Avoid gradients, pill badges, emoji icons, glass blur and big rounded cards.

## Features
- **Applications:** one box takes a link, post text or both. Categories (stored values): Job, Internship, Startup, Hackathon, Game Jam, PhD, Masters (shown as Master's), Fellowship, Unsorted (shown as Not sure). Statuses: Draft (stored as `Saved`), Applied, Interview, Offer, Rejected, with chai subtitles. Menu and Tray views, exact original links (↗), CSV export. The Recipe Book drawer holds the full `description`, checklist, notes and reminder.
- **Reading links:** a static page can't read most sites. Greenhouse, Lever, Ashby and SmartRecruiters links are read from their public job APIs. Other public links can go through Jina Reader, only after the person agrees. LinkedIn links need the text pasted, or the bookmark button.
- **Import posts:** a `.json` file (an array, or `{"items": [...]}`), a CSV, or pasted posts split by `---`. Shows a preview, skips links already saved, never replaces. Extra fields such as `descriptionStatus`, `savedDate`, `source` and `flags` are kept. Backups use the same format.
- **Skill Tapri:** self-paced tracks with small checkboxes, progress bars, a track builder and a 20-minute focus timer. Never mixed with hard deadlines.
- **Calendar:** hard deadlines with an On calendar/Off switch (`calendarSync`). Off items are left out of `.ics` downloads and lose their reminder links. `.ics` files alert 2 days and 1 day before. Optional Google Calendar embed.

## Before you finish
Check that existing saved data still loads, both themes work, and links are unchanged. Tell me what to click to test it.
