# St Paul's Carnival 2026 — Sound Map

A standalone interactive map (Leaflet + OpenStreetMap) of 20 sound systems, street
parties and venues at St Paul's Carnival, Bristol — Saturday 4 July 2026.

## How to use

Open **`index.html`** in any browser — everything (Leaflet included) is inlined in
the one file, so no build step and no CDN needed. You only need internet access for
the map tiles.

- Tap a numbered pin → venue details + a **Navigate → Google Maps** button that
  opens walking directions to that exact spot.
- **☰ List** shows all 20 spots grouped by area; tap an entry to jump to its pin.
- **📍** shows your current location on the map.

Pins are colour-coded: red = Stokes Croft & west edge (1–4), blue = Central
St Pauls (5–11), green = Grosvenor Rd & east (12–16), purple = North & parks
(17–20). Pin 13 is the First Aid & Lost Children base.

All coordinates were geocoded and cross-checked against OpenStreetMap
(Nominatim/Overpass) — street parties without a house number are pinned at the
street midpoint or named junction.

> Tip: hosting this repo on GitHub Pages gives you a URL you can open on your
> phone on carnival day.
