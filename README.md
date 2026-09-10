# robotic-company-worldwide
An interactive Mission-Control Atlas of robotics companies and innovation hubs across the globe.

Run locally with `python3 -m http.server 8000`, then open [http://localhost:8000](http://localhost:8000).

No API key is required. Internet access is required for map tiles, Leaflet, and Google Fonts.

![cover](cover-image.png)

## UI & Feature Highlights

- **Mission Control HUD Design**: High-contrast sci-fi aesthetic with ambient scanlines, radar telemetry pulses, live coordinates surveillance, and UTC clock.
- **Global Omnibox Search**: Instant, debounced search across robotics companies, city hubs, and countries with match highlighting (Shortcut: `/`).
- **Dual View Directory**:
  - **Hubs Tab**: Browse cities ranked by ecosystem density, filter by continent/region and density tier (10+, 5–9, 3–4, 1–2).
  - **Companies Tab**: Direct alphabetical directory of all robotics companies worldwide with 1-click map targeting and verified homepage links.
- **Target Dossier (Side Inspector)**: Deep-dive inspector panel showing GPS telemetry, ecosystem rank, territory info, and all registered companies in a selected hub.
- **Basemap Switcher**: Switch seamlessly between **Standard OSM** (default clean key-free view), **Cyber Dark** (OpenStreetMap with dark telemetry filter), and **Orbital Satellite** (Esri World Imagery). No API key is ever required.
- **Global Intelligence (Intel Modal)**: Visual analytics dashboard with regional company distribution percentages and top 10 global robotics super-hubs.
- **Autonomous Surveillance Tour (Auto Mode / Autopilot)**: Click **Auto Tour** or press <kbd>Space</kbd> / <kbd>A</kbd> to launch an autonomous guided flight across the world's leading robotics capitals with live progress tracking.
- **Synthesized Sci-Fi Audio FX (`SFX`)**: Zero-dependency procedural telemetry audio synthesized directly via browser Web Audio API (toggleable, default muted).
- **Global Innovation Corridor Arcs**: Toggle curved geodesic technology flow lines connecting the world's top innovation super-clusters (SF Bay Area, Shenzhen, Boston, Tokyo, Munich, Zurich, etc.).
- **1-Click Intelligence Export**: Download the entire global database directly to CSV spreadsheet format.
- **Deep Linking & Sharing**: Deep link to any hub or mode via URL hash (e.g. `#city=shenzhen`, `#search=figure`, or `#auto`) with 1-click clipboard sharing.
- **Theme Engine (Light & Cyber Dark Modes)**: Default clean, high-contrast Light theme with seamless 1-click toggle to Cyber Dark theme (<kbd>T</kbd> shortcut or header button) and local storage persistence.
- **Mobile Responsive**: Adaptive navigation bar and slide-up sheet optimized for handheld devices.
- **Quick Keyboard Shortcuts**:
  - `/` : Focus Omnibox Search
  - <kbd>T</kbd> : Toggle Light / Dark Theme
  - <kbd>Space</kbd> / <kbd>A</kbd> : Toggle Autonomous Tour (Auto Mode)
  - `Esc` : Close Dossier / Intel Modal / Clear Focus
  - `G` : Reset to Global World View
  - `R` : Target Random Hub


