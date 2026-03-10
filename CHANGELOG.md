# Changelog

All notable changes to the Shape Files folder structure.

## [1.1.0] - 2025-03-10

### Changed

- **Moved shape_files into cluster folders** — Each cluster now contains its own `shape_files/` subfolder with relevant datasets. The top-level `shape_files/` directory was removed.

### Structure

- `clusters/Education/shape_files/` — Primary_Schools, Secondary_Schools, ECCE
- `clusters/Emergency Telecommunications/shape_files/` — Digicel_Towers, Vodafone_Towers_
- `clusters/Energy/shape_files/` — Solar_and_Hydro
- `clusters/Health/shape_files/` — Aidposts, Health_Centers, Dispensaries
- `clusters/Logistics/shape_files/` — Road, Airports, Wharfs, Police_Posts, Police_Stations
- `clusters/WASH/shape_files/` — Water_Sources, Fire_Hydrants, Main_Water_Valves

---

## [1.0.0] - 2025-03-10

### Added

- **Initial reorganization** — Flattened structure reorganized into `shape_files/` and `clusters/`.

### Changed

- **shape_files/** — Raw shapefile components (`.shp`, `.shx`, `.dbf`, `.prj`, `.cpg`) grouped by dataset in subfolders (e.g. `Primary_Schools/`, `Digicel_Towers/`).
- **clusters/** — GeoJSON and QMD files grouped by humanitarian cluster (Education, Emergency Telecommunications, Energy, Health, Logistics, WASH).

### Cluster mapping

| Cluster | Datasets |
|---------|----------|
| Education | Primary Schools, Secondary Schools, ECCE |
| Emergency Telecommunications | Digicel Towers, Vodafone Towers |
| Energy | Solar and Hydro |
| Health | Aidposts, Health Centers, Dispensaries |
| Logistics | Roads, Airports, Wharfs, Police Stations, Police Posts |
| WASH | Water Sources, Fire Hydrants, Main Water Valves |
