# Simple – Voice Based Business Assistant (index.html is the working file)

A single-page billing and records assistant for a vegetable shop, controlled by voice in **Kannada, English, or both**. The assistant is **Sundri (ಸುಂದ್ರಿ)**.

## Features
- Billing by voice: items, quantities (half = 500 g, quarter, three-quarter), bargaining, discount and round-off
- Item database with per-kg / per-piece rates, changed by voice with confirmation
- Records: day, month and date-range reports, Print / PDF, CSV, backup and restore
- Credit book: part payments show PART-PAID, full payment removes the name
- Saves on the device after every action; works offline once loaded
- Five colour themes and a built-in Guide tab listing every voice command

## Run it
1. Open the live page (see below) in **Google Chrome** (voice recognition needs Chrome and internet).
2. Tap **Start Sundri**, allow the microphone, then say “ಸುಂದ್ರಿ”.
3. On Android: Chrome menu → **Add to Home screen**.

You can also open `index.html` directly from a folder or any static web host.

## Publish with GitHub Pages
1. Create a repository and upload these files.
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)` → Save.
3. Your site will be at `https://<your-username>.github.io/<repository-name>/`.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `docs/Simple-how-it-works.pptx` | 7-slide presentation of how it works |
| `.nojekyll` | Tells GitHub Pages to serve the file as it is |

## Notes
- Data is stored in the browser (`localStorage`) on each device. Use **Records → Backup** regularly.
- Speech recognition quality depends on the browser and phone.

## Licence
MIT – see `LICENSE`.
