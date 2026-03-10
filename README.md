# Shape Files

Geographic datasets for the Disaster Risk Management Information System (DRMIS), organized by humanitarian cluster.

## Structure

```
Shape Files/
└── clusters/
    ├── Education/
    ├── Emergency Telecommunications/
    ├── Energy/
    ├── Health/
    ├── Logistics/
    └── WASH/
```

Each cluster contains a `shape_files/` subfolder with one directory per dataset. Each dataset folder holds:

- **Shapefile components**: `.shp`, `.shx`, `.dbf`, `.prj`, `.cpg`
- **GeoJSON** (where exported): `.geojson` — web-friendly format for DRMIS
- **Quarto**: `.qmd` — source for conversion/analysis

---

## Existing Shapefiles by Cluster

### Education

| Dataset           | Path                                           | Shapefile | GeoJSON |
|-------------------|------------------------------------------------|-----------|---------|
| Primary Schools   | `Education/shape_files/Primary_Schools/`       | ✓         | ✓ primary.geojson |
| Secondary Schools | `Education/shape_files/Secondary_Schools/`      | ✓         | ✓ secondary.geojson |
| ECCE              | `Education/shape_files/ECCE/`                  | ✓         | ✓ ecce.geojson |

### Emergency Telecommunications

| Dataset        | Path                                                          | Shapefile | GeoJSON |
|----------------|---------------------------------------------------------------|-----------|---------|
| Digicel Towers | `Emergency Telecommunications/shape_files/Digicel_Towers/`   | ✓         | ✓ digicel_towers.geojson |
| Vodafone Towers| `Emergency Telecommunications/shape_files/Vodafone_Towers_/`  | ✓         | ✓ vodafone_towers.geojson |

### Energy

| Dataset       | Path                                    | Shapefile | GeoJSON |
|---------------|-----------------------------------------|-----------|---------|
| Solar and Hydro | `Energy/shape_files/Solar_and_Hydro/` | ✓         | ✓ solar_and_hydro.geojson |

### Health

| Dataset        | Path                                  | Shapefile | GeoJSON |
|----------------|---------------------------------------|-----------|---------|
| Aidposts       | `Health/shape_files/Aidposts/`        | ✓         | ✓ Aidpost.geojson |
| Health Centers | `Health/shape_files/Health_Centers/`  | ✓         | ✓ health_centers.geojson |
| Dispensaries   | `Health/shape_files/Dispensaries/`    | ✓         | ✓ dispensaries.geojson |

### Logistics

| Dataset        | Path                                  | Shapefile | GeoJSON |
|----------------|---------------------------------------|-----------|---------|
| Road           | `Logistics/shape_files/Road/`         | ✓         | ✓ roads.geojson |
| Airports       | `Logistics/shape_files/Airports/`     | ✓         | ✓ airports.geojson |
| Wharfs         | `Logistics/shape_files/Wharfs/`       | ✓         | —       |
| Police Posts   | `Logistics/shape_files/Police_Posts/`  | ✓         | ✓ police_posts.geojson |
| Police Stations| `Logistics/shape_files/Police_Stations/` | ✓      | —       |

### WASH

| Dataset          | Path                                      | Shapefile | GeoJSON |
|------------------|-------------------------------------------|-----------|---------|
| Water Sources    | `WASH/shape_files/Water_Sources/`         | ✓         | ✓ water_sources.geojson |
| Fire Hydrants    | `WASH/shape_files/Fire_Hydrants/`         | ✓         | ✓ fire_hydrant.geojson |
| Main Water Valves| `WASH/shape_files/Main_Water_Valves/`      | ✓         | ✓ main_water_valves.geojson |

---

## File Types

| Extension | Description |
|-----------|-------------|
| `.shp` | Main geometry (points, lines, polygons) |
| `.shx` | Shape index |
| `.dbf` | Attribute table |
| `.prj` | Coordinate reference system (CRS) |
| `.cpg` | Character encoding |
| `.geojson` | GeoJSON export for web/DRMIS |
| `.qmd` | Quarto document (conversion/analysis) |
| `.qgz` | QGIS project (Logistics/Police_Posts) |

---

## Cluster Mapping

Aligned with DRMIS humanitarian clusters:

| Cluster | Purpose |
|---------|---------|
| Education | Schools (primary, secondary, ECCE) |
| Emergency Telecommunications | Mobile network towers |
| Energy | Solar and hydro infrastructure |
| Health | Aidposts, health centers, dispensaries |
| Logistics | Roads, airports, wharfs, police |
| WASH | Water sources, fire hydrants, valves |
