# The Guessr Atlas 🌍

A GeoGuessr-style trivia game with four modes, playable in any browser from a single HTML file.

**[Play it here](https://YOUR-USERNAME.github.io/guessr-atlas/)** (after enabling GitHub Pages — see below)

## Game modes

| Mode | Clue | Answer |
|---|---|---|
| 🗣️ **ProverbGuessr** | A folk proverb in its original language + English translation (53) | Country (point) |
| 🐉 **MythGuessr** | A folklore creature's description + classic artwork (34) | Its homeland **region** — full points anywhere inside |
| 💰 **CurrencyGuessr** | A real banknote with the country's name blacked out (38) | Country (point) |
| 💍 **WeddingGuessr** | A real wedding tradition, with photos where available (38) | Country (point) |

## How it works

- 5 rounds per game, up to 5,000 points each (GeoGuessr-style distance decay).
- Click the map to drop a pin; country names on the map appear only when zoomed in.
- Click any clue image to enlarge it (redactions stay in place).
- Every reveal teaches you the origin, language, and story behind the clue.
- **Play with friends:** share your challenge code — the same code deals identical rounds in the same mode. Compare scores and ranks, from *Village Apprentice* to *World Elder*.

## Running it

Open `index.html` in a browser. That's it — no build, no dependencies to install.

An internet connection is needed for map tiles (CARTO/OpenStreetMap) and images, which are hotlinked live from Wikipedia / Wikimedia Commons; nothing is stored in this repository.

## Hosting on GitHub Pages

1. Push this repository to GitHub.
2. Repository **Settings → Pages → Source**: select branch `main`, folder `/ (root)`.
3. Your game will be live at `https://<username>.github.io/<repo-name>/`.

## Credits

- Map tiles: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, © [CARTO](https://carto.com/attributions)
- Banknote, creature, and wedding images: [Wikimedia Commons](https://commons.wikimedia.org) (hotlinked; individual licenses apply per file)
- Map rendering: [Leaflet](https://leafletjs.com)
- Fonts: [Fraunces](https://fonts.google.com/specimen/Fraunces) & [Karla](https://fonts.google.com/specimen/Karla) via Google Fonts
- Inspired by GeoGuessr, FoodGuessr, and EthnoGuessr
