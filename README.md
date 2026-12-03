# Elba Structural WebGIS

An interactive, mobile-first WebGIS and 3D terrain viewer built to document 20 key geological outcrops across Elba Island (Northern Tyrrhenian Sea, Italy). Designed as a digital field companion, it combines a custom Leaflet StoryMap interface with a georeferenced structural map, a W–E cross-section viewer, and a customized WebGL 3D elevation model.

**Live Demo:** [affioramentielba.netlify.app](https://affioramentielba.netlify.app)

---

## Key Features

- **Mobile-First StoryMap Interface:** Custom floating bottom-sheet layout inspired by native mapping apps, featuring smooth camera fly-to animations that keep the selected outcrop centered in the unobstructed viewport, sequential navigation across all 20 field stops, and **horizontal swipeable photo galleries** supporting multiple field shots per outcrop.
- **Thematic Filtering:** Filter outcrops dynamically across four main geological themes:
  - Subduction & Mélange
  - Extension & LANF (Zuccale Fault)
  - Magmatism
  - Mineralizations & Skarn
- **Georeferenced Geological Overlay & Legend (2D & 3D):** Toggleable structural map of Elba Island (Complexes I–V, Monte Capanne and Porto Azzurro plutons, major thrusts and normal faults) aligned in QGIS using Thin Plate Spline (TPS) transformation and paired with a live opacity slider and interactive legend in both 2D and 3D views.
- **Geological Cross-Section Viewer:** Full-screen modal displaying the W–E structural cross-section across the Zuccale low-angle normal fault.
- **Unified 3D Terrain Exploration:** Customized `Qgis2threejs` WebGL viewer matching the 2D UI and theme colors, featuring:
  - Direct deep-linking between 2D and 3D on the same outcrop (`#stop=N`).
  - Smart **Vista da qui** oblique camera fly-to (automatically oriented from the sea/valley) and **Vista d'insieme** reset.
  - Overlapping outcrop selector chips for closely spaced stops (e.g., Sant'Andrea, Cavo, Zuccale).
  - **Geodesic Distance & Elevation Tool:** Click any point on the 3D terrain to inspect coordinates/elevation and measure true WGS84 geodesic distances (Vincenty inverse formula, correcting Web Mercator projection distortion).
- **Dynamic Geodesic Scale Bar:** Real-time WGS84 scale bar in both 2D and 3D modes, paired with custom dark-glass zoom controls.

---

## How to Explore the WebApp

### 2D StoryMap Mode
1. **Browse Outcrops:** Tap any numbered marker on the map—or press **Esplora gli stop**—to open the bottom sheet with tectonic unit, lithology, structural notes, and field photos. Use the previous/next buttons to follow the 4-day field itinerary in order.
2. **Swipe Field Photos:** On stops with multiple images (e.g., Cavo, Crocette, Procchio, Rio Marina, Spiagge Nere), swipe horizontally on the photo strip to view outcrop overviews, structural close-ups, and sketches.
3. **Filter by Theme:** Use the thematic pills at the top to isolate specific geological processes.
4. **Overlay Geology & Cross-Section:** Toggle **Carta Geologica** to adjust transparency via the opacity slider and inspect the legend, or open **Sezione** for the W–E structural cross-section.
5. **Jump to 3D:** Click **Vista 3D** to open the 3D overview—or, if an outcrop card is open, fly directly to that exact stop in 3D.

### 3D Terrain Mode
1. **Navigate the Relief:** Drag to orbit, pinch/scroll or use the **+/−** buttons to zoom, and right-click drag (or two-finger drag on mobile) to pan across Monte Capanne, the central sector, and Monte Calamita.
2. **Inspect Outcrops:** Click any colored sphere to open its full field card, switch between nearby stops via chips, orbit around it, or jump back to the 2D map on the same stop (**Apri in 2D →**).
3. **Measure & Query Terrain:** Click anywhere on the terrain or sea to read coordinates, elevation, and nearest outcrop distance, or launch **Misura distanza** to measure geodesic distance and elevation change between multiple points.
4. **Toggle Layers:** Use the top-left bar to switch **Carta Geologica** (with live opacity legend) and **Affioramenti** on or off, or reset the camera with **Vista d'insieme**.

---

## Tech Stack

- **GIS & Data Processing:** QGIS, GDAL (Thin Plate Spline georeferencing & raster conversion), `qgis2web` (GeoJSON/JS data export), `Qgis2threejs` (multi-material 3D WebGL scene).
- **Frontend:** Vanilla HTML5, CSS3 (responsive mobile layout, CSS scroll-snap galleries), JavaScript (ES6, Vincenty WGS84 geodesic math).
* **Mapping & 3D:** Leaflet.js, Three.js (via `Qgis2threejs`), Proj4js.
- **Deployment:** Netlify (continuous deployment via GitHub).

---

## Data & Cartography References

* **Geological Map Overlay:** Digitized and georeferenced from the educational map provided by the course professor (*Geologia e Laboratorio II*, Sapienza University of Rome), based on the classic 5-Complex tectonic framework of Elba Island (*Trevisan, 1950; Barberi et al., 1969; Pandeli et al., 2013*).
* **Field Data:** Structural measurements, outcrop descriptions, and field photographs recorded during the October 2026 geological field camp.
* **Basemap & Elevation:** Google Satellite imagery (2D/3D) and digital elevation model (DEM) processed in QGIS.

---

## Project Structure

```text
.
├── index.html                     # Main 2D StoryMap application (HTML/CSS/JS)
├── css/                           # Leaflet stylesheets
├── js/                            # Leaflet core libraries
├── data/
│   └── affioramenti_elba_3.js     # GeoJSON dataset of the 20 outcrops (shared by 2D & 3D)
├── images/
│   ├── geologia_elba_geo.png      # TPS-georeferenced geological map overlay
│   └── sezione_elba.png           # W-E structural cross-section
├── foto/                          # Outcrop field photographs and structural close-ups
└── 3d/
    └── index.html                 # Customized Qgis2threejs 3D viewer with HUD, cards & geodesic tools

