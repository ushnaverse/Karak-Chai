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
- The list lives in a private Firestore database (Firebase's free plan), behind Google sign-in. No other backend. While `CLOUD` is `null` in `index.html`, everything stays in localStorage.
- `firestore.rules` allows only the owner's account. The rules in use are pasted in the Firebase console with the real address. Never commit that address.
- Preserve exact original URLs. Never replace them with generic domains.
- Keep edits focused, minimal and easy to test locally.
- Don't rename storage keys or change saved data formats without a migration that keeps existing data.
- Keep the UI warm, dhaba-styled, low-overwhelm and anti-slop.
- Never put personal details, CV text or API keys in this repo. The one exception is Firebase's public web config in `CLOUD`, which only names the project. Never commit a service account or any other secret.

## Tech
- HTML, Tailwind CSS and Google Fonts via CDN, custom CSS, vanilla JS
- GitHub Pages, from the root of `main`
- Firestore: `users/{uid}/items/{kind:id}`, each `{kind, id, json, pos}`. `json` is the item exactly as the app keeps it, and kinds are `app`, `track`, `note`, `event` and `pref`. `takeIn` reads them and `push` sends only what changed. Never replace this with one big document (the limit is 1 MiB).
- Moving online: the first sign-in merges the browser's list into the database, waits for the database to confirm, then clears the local lists. `karakchai_before_online` keeps a spare copy, `karakchai_online` marks the browser as moved, and `karakchai_unsent` holds changes the database refused. Offline changes wait in Firestore's own cache.
- Inbox: updates prepared elsewhere are added to `/inbox` as `{code, json, at}`, which the rules allow only with the secret code. The app applies them when opened (`takeUpdate`) and then empties it. Updates never remove an item, bring back a deleted one, replace the person's notes or move a status backwards. Never commit the code.
- Sign-in always shows Google's account picker, and every failure is explained in the `gate` panel with what to do next. Keep it that way.
- Theme and motion stay per device.
- localStorage keys (used until a browser moves online): `karakchai_applications_v1`, `karakchai_upskill_v1`, `karakchai_theme`, `karakchai_gcal_embed`, `karakchai_reader` (`on` once Jina Reader is allowed), `karakchai_motion` (`off` when paused), `karakchai_brew` (today's small steps, `{day, n}`), `karakchai_board_v1` (`{notes, events, copiedOn}`). A list that can't be parsed is copied to `<key>_unreadable` before a fresh one is written.

## Look
Full Pakistani truck art: sunburst sky, mountains, a dhaba with a chaiwala pouring chai, a painted truck, hanging chains, and yellow, pink, green, teal and blue with thick dark outlines. Fonts are Rozha One (headings), Hind (text), Kalam (post-its) and Noto Nastaliq Urdu. Text sits on calm cream or dark panels, so it stays easy to read.
- Theme colours are CSS variables at the top of `<style>`, listed once for light and once for dark. Use `text-ink`, `text-soft`, `bg-surface` for anything with text. Painted pieces use fixed truck-art colours.
- Illustrations are inline SVG in `ART`. `still` is drawn once as a picture (with the hand-drawn wobble) and `move` animates on top. Keep animations to transform and opacity, so phones stay smooth.
- All motion must stop with Pause motion (`html.calm`) and with the device's reduced-motion setting.
- No streaks, overdue labels or anything that shames.

## Features
- **Applications:** one box takes a link, post text or both. Categories (stored values): Job, Internship, Startup, Hackathon, Game Jam, PhD, Masters (shown as Master's), Fellowship, Unsorted (shown as Not sure). Statuses: Draft (stored as `Saved`), Applied, Interview, Offer, Rejected, with chai subtitles. Every item has Edit and Delete (Delete asks first, and syncs). Menu and Tray views, exact original links (↗), CSV export. The Recipe Book drawer holds the full `description`, checklist, notes and reminder.
- **Reading links:** a static page can't read most sites. Greenhouse, Lever, Ashby and SmartRecruiters links are read from their public job APIs. Other public links can go through Jina Reader, only after the person agrees. LinkedIn links need the text pasted, or the bookmark button.
- **Import posts:** a `.json` file (an array, or `{"items": [...]}`), a CSV, or pasted posts split by `---`. Shows a preview, skips links already saved, never replaces. Extra fields such as `descriptionStatus`, `savedDate`, `source` and `flags` are kept. Backups use the same format plus `savedTracks` and `board`, and importing one brings those back too. A file may also carry `events` and `tracks`, which are offered after its posts.
- **Today's brew:** small steps turn the pot from milk to golden karak. It starts fresh each day. Bigger moments play a chai pour.
- **Skill Tapri:** each self-paced track is a road trip from Karachi to Khunjerab, one stop per step. Steps can have their own `url`. A 20-minute focus timer brews a pot. Never mixed with hard deadlines.
- **Calendar:** Week and Month boards show deadlines, copied Google dates and post-its. Post-its are dragged, or tapped then placed, and are saved with everything else; each can be opened in Google Calendar to add it there. The Google view embeds the person's own calendar. Deadlines have an On calendar/Off switch (`calendarSync`) that controls the board and the `.ics` download, which alerts 2 days and 1 day before.
- **Setup links:** `#setup=` carries `{events, tracks, email, retire}` as base64url JSON (`z.` prefix for deflate-raw). The app asks before adding. The same JSON works in Import. Never commit real ones.

## Before you finish
Check that existing saved data still loads, both themes work, and links are unchanged. Tell me what to click to test it.
