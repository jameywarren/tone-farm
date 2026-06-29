# tone.farm

Landing page for **Tone Farm** — a complete guitar signal chain in software (pedals, amp, cab, and the room it's played in). A Warren Labs product, in development.

The plugin source lives in the separate `sanctum` repo. This repo is just the static marketing site.

## Hosting

Static site served by **GitHub Pages** from the `main` branch root (mirrors the `warrenlabs-site` setup).

- `index.html` — the whole site (single file, no build step)
- `CNAME` — custom domain `tone.farm`
- `.nojekyll` — serve files as-is, skip Jekyll
- `assets/brand/` — favicon / app-icon (dark brand tile + amber wave-W mark, `tonefarm_favicon_*`), the amp-cabinet product image (`tonefarm_appicon_1024`, used for the OG/social card), and the Warren Labs mark

Deploy = push to `main`. No build, no Actions.

## DNS (apex domain)

Point `tone.farm` at GitHub Pages' apex IPs (A / AAAA records) and add a `www` CNAME → `<user>.github.io`. See the deploy notes for the exact records.

## Notes / TODO

- **Signup form** uses a `mailto:` handoff to `jamey@jameywarren.com` — no backend. Swap to a real list provider later if desired.
- **Frequency-response curve** is a modeled amp + 1×12 cab response (low-end roll-off, ~150 Hz cab resonance, ~2.5 kHz presence peak, speaker-cab cliff above 5 kHz). Replace with measured data as sections are finished.
- **Room photos** (old school building, the auditorium, the stairwell) to be added when available.
- **OG image** currently the square app icon — replace with a proper social card later.

## Credit

Design imported from Claude Design (`Tone Farm.dc.html`) and re-implemented as standalone static HTML/JS.
