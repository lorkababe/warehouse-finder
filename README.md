# Warehouse Finder

Finds the nearest warehouses to an address by road, with estimated drive time.

- Lists: ALL EMEA customers (318), NetApp (111), COLT (46) – from the "Warehouses Locator" map export, 1 Dec 2026.
- Address search: OpenStreetMap Nominatim.
- Road distance / drive time: OSRM (OpenStreetMap), passenger car, no live traffic.

Everything is in `index.html`; no build step. Hosted with GitHub Pages.

## Updating the warehouse list

Export the map again (My Maps → ⋮ → Download KML → tick "Export to a .KML file") and regenerate the `RAW` data array in `index.html`.
