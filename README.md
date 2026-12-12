# persona

An offline, all-in-one personal app that runs in your browser. Notes, media library, prayer times, finance and vehicle care in one place, with no account and no server.

## Features

### Diary
- **Quick Notes** and **Notes** with rich text, locking and search
- **Reminders** for the small things you shouldn't forget
- **Preview**: drag and drop a `.md` file (or `.txt`, `.json`, `.yml`, `.csv`) to read it in a clean, README-style layout. Open several files at once, each with its own tab. Files are saved with the rest of your data (and in Cloud sync if it's on), and deleted automatically 30 days after you last open them
- **Courses** with tasks per subject

### Entertainment
- **Movies** and **Series** with posters, trailers and watchlists (via TMDB, needs your own API key)
- **Songs** with Apple Music and Spotify links, playlists, podcasts and library import
- **Books** with covers and a To Be Read list
- Trailers can start muted or with sound (Settings > Apps)

### Pray
- Prayer times for your city, with adhan reminders
- Fasting calendar with Hijri date adjustment
- Dzikir counter with your own custom dzikir and one year of history

### Finance
- Income and expenses by category
- Cashflow per month with a donut chart

### Vehicle
- **Fuel Check**: log fill-ups, see km/L, cost per km and monthly spend. Fuel prices for Pertamina, Shell, BP and Vivo grouped by octane (RON 90 to 98). Save fill-ups as one-tap templates. Fill-ups can be added to Finance automatically
- **Motorcycle** and **Car**: add as many vehicles as you like. The parts list matches each vehicle's specs (transmission, fuel system, cooling, brakes) so service reminders fit your bike or car
- Vehicle documents, tax and license expiry reminders

### App
- Reorder the sidebar by dragging, including Pray, Finance and Vehicle
- English or Indonesian interface
- Light and dark theme
- Works offline (service worker), with an **Offline Mode** toggle that blocks all internet use
- Installable as a web app on phone and desktop

## Your data

Everything is stored in your browser (localStorage, with a copy in IndexedDB). Nothing leaves your device unless you turn on Cloud sync.

Clearing your browser's site data deletes it, so keep it safe with one of these:

- **Cloud sync** (Settings > Data): saves all your data to a private GitHub Gist, encrypted with a password only you know. Connect again on any device or after clearing cookies to get everything back.
- **Export backup** (Settings > Data): downloads a single JSON file, covers included. Use **Import backup** to restore it.

## Run it

persona is a single `index.html` with no build step.

```bash
python3 -m http.server 4173
```

Then open http://localhost:4173. Any static host works too (Vercel, Netlify, GitHub Pages).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: markup, styles and scripts |
| `sw.js` | Service worker for offline use |
| `fuel-prices.json` | Current fuel prices, fetched once a day by Fuel Check |
| `LICENSE` | MIT license |

## Updating fuel prices

Edit `fuel-prices.json` with the latest official prices and push. persona picks up the new prices within a day.

```json
{
  "date": "2026-12-09",
  "prices": { "Pertalite": 10000, "Pertamax": 15950 }
}
```

## License

[MIT](LICENSE)
