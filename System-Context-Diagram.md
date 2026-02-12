```mermaid
flowchart LR
  U1[Emergency analysts / decision makers] -->|view and query results| SYS[Damage Assessment Platform]
  U2[ML and Geo engineers] -->|run pipelines and monitor| SYS

  IN1[Pre-disaster imagery] -->|COG or GeoTIFF| SYS
  IN2[Post-disaster imagery] -->|COG or GeoTIFF| SYS
  IN3[FEMA labels or reference data] -->|labels| SYS

  SYS -->|damage outputs and metrics| OUT1[Geospatial dashboard]
  SYS -->|API responses| OUT2[Chat or query interface]

  EXT1[Basemap or GIS services] <-->|tiles or geocoding optional| SYS

```