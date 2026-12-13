# Bengaluru Hospital Access Map

**Live map:** https://sumadhwa-kulkarni.github.io/bengaluru-hospital-access/

**Question:** Which parts of Bengaluru are far from a mapped hospital?

**Features:** adjustable coverage radius (0.5–3 km), click any spot to find the nearest hospital.

**Data:** OpenStreetMap via Overpass Turbo, downloaded [date].

**Tools:** Leaflet, JavaScript, Overpass API, GitHub Pages.

**Method:** buffers around each hospital point and straight-line nearest-neighbour distance.

**Limitations:** not road distance or travel time; OpenStreetMap may be incomplete or include small clinics.
