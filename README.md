# Banff & Canadian Rockies — 5-Day Itinerary

An interactive 5-day trip map for Banff, Lake Louise, the Icefields Parkway, and Yoho National Park. Built as a single static HTML file — drops into GitHub Pages with zero build step.

## Live site

Once deployed: `https://biagdev.github.io/banff-itinerary/`

## What's inside

- **Interactive Leaflet map** with terrain tiles (OpenTopoMap) showing all 22 stops across 5 days
- **Custom numbered pins** with click-to-expand details, notes, and Google Maps directions
- **Day-by-day sidebar** with timestamps, durations, and tour-guide notes
- **Routes** drawn between stops as dashed polylines
- **Mobile responsive** — friends can use it on their phones during the trip
- **No build step** — pure HTML/CSS/JS, no dependencies to install

## Deploy to GitHub Pages (3 minutes)

### Option A: New dedicated repo (recommended)

```bash
# 1. Create a new repo on GitHub called "banff-itinerary"
# 2. Locally:
git clone https://github.com/biagdev/banff-itinerary.git
cd banff-itinerary

# 3. Drop index.html in the root
# 4. Commit and push
git add .
git commit -m "Initial itinerary"
git push origin main

# 5. On GitHub: Settings → Pages → Source: "Deploy from branch" → main → / (root) → Save
```

Site goes live at `https://biagdev.github.io/banff-itinerary/` within ~1 minute.

### Option B: Subdirectory on your existing site

If you want it under `biagdev.github.io`:

```bash
# In your existing biagdev.github.io repo:
mkdir banff
cp index.html banff/index.html
git add .
git commit -m "Add Banff itinerary"
git push
```

Lives at `https://biagdev.github.io/banff/`.

## Share with the group

Send the URL. Works on every modern browser, desktop or mobile. No login required.

## Editing the itinerary

All trip data lives in one place — the `ITINERARY` array at the top of the `<script>` block in `index.html`. Each stop has:

```javascript
{
  time: "9:30 AM",
  duration: "1h",
  name: "Peyto Lake Viewpoint",
  highlight: true,          // optional — turns pin amber
  lat: 51.7171414,
  lng: -116.507574,
  notes: "Tour-guide tip goes here...",
  mapsUrl: "https://www.google.com/maps/..."
}
```

To add/remove/edit stops, just change the array, commit, push. Site updates within a minute.

## Customization

- **Colors**: CSS variables at the top of `<style>` — change `--accent` to swap the brand color
- **Fonts**: Fraunces (display) + DM Sans (body), loaded from Google Fonts
- **Map tiles**: Currently OpenTopoMap. Swap the `L.tileLayer(...)` URL for Esri, OpenStreetMap, or any other provider
- **Trip dates**: Update the `Summer 2026` text in the hero `eyebrow` div

## Credits

- Map: [Leaflet](https://leafletjs.com/) + [OpenTopoMap](https://opentopomap.org/)
- Place data: Google Places API
- Designed and built with [Claude](https://claude.ai)
