# Mobile GNSS Infrastructure Survey & Field-to-Desktop Synchronization (QField / QGIS)

## Project Overview
An end-to-end mobile GIS field data collection workflow designed to capture, classify, and geotag municipal built infrastructure assets using **QField**, **QFieldCloud**, and **QGIS 3.44**.

## Spatial Workflow & Architecture
1. **Schema & Form Configuration (QGIS):** Built a point vector schema (`City_Infrastructure`) configured with custom attribute forms, domain dropdown constraints, and relative-path camera attachment widgets for streamlined mobile entry.
2. **Cloud Packaging & Mobile Capture (QField / QFieldCloud):** Packaged the project for offline-capable mobile deployment and conducted a multi-day field survey (October 2026) capturing **11 geotagged infrastructure features** (commercial buildings, residential structures, and municipal signage) with timestamped field photography.
3. **Round-Trip Synchronization & Cartography (QGIS 3.44):** Synchronized field edits and photo attachments from QFieldCloud back to desktop QGIS to validate spatial accuracy (`EPSG:26918` / NAD83 UTM Zone 18N) and produce a final cartographic asset map (`City_Infra6 Map.pdf`).

## Repository Structure
* `data/` — Georeferenced vector shapefile (`City_Infrastructure.*`, `EPSG:26918`) and configured QGIS project file (`Smith_Assignment 6_10042026.qgz`) with QField attribute form widgets.
* `outputs/` — Final cartographic layout (`City_Infra6 Map.pdf`) displaying geotagged field survey locations.
* `docs/` — Survey workflow documentation and project specifications.

## Key Engineering Takeaways
* **Data Integrity at Capture:** Enforcing constrained attribute domains on mobile forms eliminates post-processing cleanup and ensures schema consistency across multi-day field campaigns.
* **Field-to-Office Interoperability:** Validated cloud synchronization workflows essential for enterprise field utilities (directly analogous to **ArcGIS Field Maps** and **Survey123** enterprise deployments).
