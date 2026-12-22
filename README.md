# Shivani & Nikitesh — Wedding Invitation

A mobile-first, single-page wedding invitation. Plain HTML, CSS and JavaScript — no build step.

## Run it
Open `index.html` through any static server (for example `python3 -m http.server`) and visit http://localhost:8000.
Opening the file directly also works, but images load most reliably through a server.

## Edit the details
All wedding information lives in the `CONFIG` object near the top of the `<script>` in `index.html`:
names, dates, events and times, venues and map searches, the WhatsApp RSVP link and the button copy.
The page renders itself from that object.

## Structure
- `index.html` — the whole site (styles, markup templates, script)
- `assets/` — artwork cut-outs (`op-*.webp` for the opening doors, `card-*.webp` and `rail-*.webp` for the invitation card, plus vines, lotus, orange sprig and `og.jpg` for link previews)
- `.github/workflows/pages.yml` — publishes to GitHub Pages on a `v*` tag or manual run

## Design tokens
`--deep #3B0912`, `--maroon #5A0F1C`, `--wine #921d38`, `--gold #C9A24B`, `--light-gold #ECD596`, `--ivory #FBF4E6`, `--ink #3A2A22`.
Fonts (Google Fonts): Cinzel, Cinzel Decorative, Yatra One, Kurale, Cormorant Garamond, Great Vibes.

## Using it in Claude Design / Claude
Upload this zip (or the unzipped folder) and ask Claude to publish `index.html` as an artifact, keeping the `assets/` folder next to it.
