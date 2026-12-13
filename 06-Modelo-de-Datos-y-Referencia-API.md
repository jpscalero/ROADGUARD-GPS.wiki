# Modelo de Datos y Referencia API — ROADGUARD GPS

Navegación Wiki: [Inicio](Home) · [Arquitectura y Módulos](01-Arquitectura-y-Modulos) · [Fuentes de Datos y Sistema de Confianza](05-Fuentes-de-Datos-y-Sistema-de-Confianza) · **Modelo de Datos y Referencia API**

---

## 1. Modelo de datos independiente (PostgreSQL 16 + PostGIS 3.4)

El esquema de producción en [backend/sql/schema_postgis.sql](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/sql/schema_postgis.sql) y [04_modelo_datos.md](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/04_modelo_datos.md) desacopla los datos propios de ROADGUARD respecto a los formatos externos (DATEX II v3.7, CAP v1.2, OSM XML) mediante **16 entidades independientes (Parte 24)** y la tabla de auditoría inmutable `entity_change_history`.

### 1.1 Las 16 entidades + auditoría y sus índices espaciales `GIST`

| # | Entidad (Parte 24) | Tabla SQL (`schema_postgis.sql`) | Índice `GIST` (SRID `4326`) / Restricciones clave |
| :-: | :--- | :--- | :--- |
| 1 | `Usuarios` | `users` | `reputation_score`, `gdpr_consents`, `account_status`, `deleted_at` |
| 2 | `Vehículos` | `vehicles` | `height_cm`, `width_cm`, `length_cm`, `weight_kg`, `axle_load_kg`, `adr_hazmat`, `dgt_env_label` |
| 3 | `Rutas` | `routes` | `idx_routes_geom_line` (`GIST (geom_line)`) |
| 4 | `Trayectos` | `trips` | `idx_trips_path_geom` (`GIST (trimmed_path_geom)` recortada por privacidad) |
| 5 | `Señales` | `traffic_signs` | `idx_traffic_signs_geom` (`GIST (geom_point)`) + `chk_sign_limit_truth` (`RV-01`) |
| 6 | `Radares` | `enforcement_points` | `idx_enforcement_geom_point` (`GIST (geom_point)`), `idx_enforcement_section_geom` (`GIST (section_geom)`) + **`chk_strict_enforcement_taxonomy`** |
| 7 | `Incidencias` | `incidents` | `idx_incidents_geom_point` (`GIST (geom_point)`), `idx_incidents_area_geom` (`GIST (area_geom)`) |
| 8 | `Reportes` | `community_reports` | `idx_community_reports_geom` (`GIST (geom_point)`) + bloqueo `CHECK` de controles policiales |
| 9 | `Confirmaciones` | `report_confirmations` | `idx_confirmations_geom` (`GIST (voter_geom)`) + unicidad por usuario y objetivo |
| 10 | `Fuentes` | `data_sources` | `source_category`, `license_name`, `attribution_text`, `base_reliability` |
| 11 | `Estadísticas` | `trip_statistics` | `verified_limit_compliance_pct`, `verified_limit_coverage_pct` |
| 12 | `Favoritos` | `favorites` | `idx_favorites_geom` (`GIST (geom_point)`) |
| 13 | `Mapas` | `offline_map_regions` | `idx_offline_regions_geom` (`GIST (boundary_geom)`), `sha256_checksum` |
| 14 | `Alertas` | `alert_events` | `idx_alert_events_geom` (`GIST (trigger_geom)`), snapshot de fuente y confianza |
| 15 | `Configuraciones` | `user_settings` | `speed_margin_kmh` (`0, 3, 5, 10, 15`), audio, Bluetooth HFP/A2DP |
| 16 | `Suscripciones` | `subscriptions` | `tier` (`FREE`, `PREMIUM`, `PREMIUM_PLUS`), estado y periodo de gracia |
| — | *Auditoría / Historial* | `entity_change_history` | Trazabilidad inmutable de cambios de estado, versión y `confidence_score` |

### 1.2 Invariante estricto `RADAR` vs. `CAMERA` vs. `CONTROL`
La restricción `chk_strict_enforcement_taxonomy` en `enforcement_points` impide a nivel de base de datos mezclar semánticas:
- **`RADAR`:** `RADAR_FIXED`, `RADAR_SECTION_START`, `RADAR_SECTION_END`, `RADAR_RED_LIGHT`, `RADAR_MOBILE_REPORTED` (sin notas de cámara o control).
- **`CAMERA`:** `CAMERA_TRAFFIC_DGT`, `CAMERA_SEATBELT_PHONE`, `CAMERA_OCR_ZBE` (exige `speed_limit_kmh IS NULL` y `section_geom IS NULL`).
- **`CONTROL`:** `CONTROL_ZBE_BOUNDARY`, `CONTROL_WEIGHT_ADR` (exige `speed_limit_kmh IS NULL`).

### 1.3 Diagrama Entidad-Relación (`erDiagram`)

```mermaid
erDiagram
    USERS ||--o{ VEHICLES : "owns"
    USERS ||--|| USER_SETTINGS : "configures"
    USERS ||--o{ SUBSCRIPTIONS : "holds"
    USERS ||--o{ FAVORITES : "saves"
    USERS ||--o{ ROUTES : "requests"
    USERS ||--o{ TRIPS : "drives"
    USERS ||--o{ COMMUNITY_REPORTS : "submits"
    USERS ||--o{ REPORT_CONFIRMATIONS : "votes"
    USERS ||--o{ TRIP_STATISTICS : "aggregates"

    VEHICLES ||--o{ ROUTES : "constrains"
    VEHICLES ||--o{ TRIPS : "used_in"
    ROUTES ||--o{ TRIPS : "instantiates"
    TRIPS ||--|| TRIP_STATISTICS : "summarizes"
    TRIPS ||--o{ ALERT_EVENTS : "triggers"

    DATA_SOURCES ||--o{ TRAFFIC_SIGNS : "provides"
    DATA_SOURCES ||--o{ ENFORCEMENT_POINTS : "provides"
    DATA_SOURCES ||--o{ INCIDENTS : "provides"
    DATA_SOURCES ||--o{ OFFLINE_MAP_REGIONS : "builds"

    COMMUNITY_REPORTS ||--o{ REPORT_CONFIRMATIONS : "receives"
    INCIDENTS ||--o{ REPORT_CONFIRMATIONS : "receives"
    TRAFFIC_SIGNS ||--o{ REPORT_CONFIRMATIONS : "receives"

    ENFORCEMENT_POINTS ||--o{ ALERT_EVENTS : "generates"
    TRAFFIC_SIGNS ||--o{ ALERT_EVENTS : "generates"
    INCIDENTS ||--o{ ALERT_EVENTS : "generates"
```

---

## 2. Contrato OpenAPI 3.1.0 (`docs/api/openapi.yaml`)

La especificación de arquitectura objetivo en [docs/api/openapi.yaml](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/api/openapi.yaml) y [05_diseno_apis.md](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/05_diseno_apis.md) está validada bajo **OpenAPI `3.1.0`** con:
- **`25` paths** y **`25` operaciones** únicas.
- **`47` esquemas** tipados (incluyendo `TrustMetadata`, `TrafficSignItem`, `EnforcementPointItem`, `RouteAlternative`, `OfflineRegionManifest`, `ProblemDetails` RFC 9457 y flujos RGPD).
- Autenticación `bearerAuth` (`JWT`), cabeceras de cuota `X-RateLimit-*`, `Idempotency-Key` en mutaciones críticas y concurrencia optimista `If-Match`.

---

## 3. Referencia completa de endpoints implementados en `backend/roadguard_api/server.py`

El servidor ejecutable en Python 3.12 ([server.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/server.py)) implementa todos los flujos de las Fases 1–6 (guía práctica paso a paso en [API_QUICKSTART.md](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/API_QUICKSTART.md)):

| Categoría | Método y ruta | Descripción y reglas verificadas |
| :--- | :--- | :--- |
| **Salud** | `GET /health` | Estado del servicio, versión y timestamp UTC. |
| **Vía y Señales** | `GET /v1/signs/nearby?lat=..&lon=..&radius_m=..&bearing=..` | Señales `ES:*` filtradas por rumbo y desplazamiento lateral; conserva `UNKNOWN` (`maxspeed_kmh: null`). |
| | `GET /v1/enforcement/nearby?lat=..&lon=..&radius_m=..&bearing=..&country=ES` | Filtra por `device_category` (`RADAR`, `CAMERA`, `CONTROL`) y aplica geo-cumplimiento (`ES`, `FR` *Zones de danger*, `DE` desactivado, `CH` purgado). |
| | `GET /v1/incidents/nearby?lat=..&lon=..&radius_m=..` | Incidencias SRTI, avisos AEMET y reportes activos (con expiración automática). |
| **Comunidad** | `POST /v1/reports` | Requiere `Idempotency-Key` (`409` si difiere el cuerpo); bloquea controles policiales/alcohol/drogas (`422 LEGAL_CATEGORY_FORBIDDEN`) y anomalía cinemática (`422 KINEMATIC_ANOMALY`). |
| | `POST /v1/reports/{report_id}/confirm` | Votos `STILL_PRESENT`, `RESOLVED`, `INCORRECT_LOCATION` dentro de `1000 m` recalculando `confidence_score` y reputación por calidad. |
| **Rutas y Predict** | `POST /v1/routes/compare` | Router A*/Dijkstra (`FASTEST`, `SHORTEST`, `NO_TOLLS`, opcional `EFFICIENT`), restricciones (`height_m`/`weight_t`/`zbe_badge`), maniobras, carriles y `is_estimated: true`. |
| | `GET` / `POST /v1/predict/corridor` | `ROADGUARD PREDICT`: curvatura de Menger, pendiente real y advertencias `is_inferred: true`. |
| | `GET` / `POST /v1/roads/intelligence` | Inspección previa de carriles, límites, pasos de peatones, zonas escolares, obras y frescura. |
| **Búsqueda y POIs** | `GET /v1/search?q=..&lat=..&lon=..&user_id=..` | Búsqueda insensible a tildes (o vía Nominatim con `--real-data`). |
| | `GET /v1/services/nearby?lat=..&lon=..&radius_m=..&category=..` | 12 categorías POI sin inventar precios ni plazas (`fuel_price_eur_l: null`, `available_spots: null`). |
| **Usuario** | `GET` / `POST /v1/favorites`, `DELETE /v1/favorites/{id}` | Gestión de ubicaciones favoritas del usuario. |
| | `GET` / `POST /v1/vehicles` | Perfiles dimensionales y distintivo ambiental DGT (`0`, `ECO`, `C`, `B`, `NONE`). |
| | `GET` / `PUT /v1/settings` | Márgenes `0, 3, 5, 10, 15 km/h`, modo audio y canal Bluetooth. |
| **Auth y Planes** | `POST /v1/auth/register`, `login`, `refresh`, `logout`, `GET /v1/auth/me` | PBKDF2-HMAC-SHA256 + JWT HS256 (`15 min`) + rotación de `refresh_token` con detección de reutilización (`401 REFRESH_TOKEN_REUSE_DETECTED`). |
| | `GET /v1/subscriptions/catalog`, `GET` / `PUT /v1/subscriptions`, `POST /v1/subscriptions/restore`, `GET /v1/subscriptions/check` | Catálogo `FREE` / `PREMIUM` / `PREMIUM_PLUS`, actualización con `billing_period`, `purchase_source`, `product_id` y `purchase_token` (hash `SHA-256` en SQLite) y restauración sin bloqueo de seguridad vial. |
| **Offline, Stats, AI, OBD, SSE** | `GET /v1/offline/regions` | Catálogo regional España (`ES-MD`, `ES-CT`, `ES-AN`, `ES-PV`, `ES-VC`, `ES-GA`, `ES-ALL`). |
| | `GET /v1/offline/regions/{region_id}/download` | Paquete `application/gzip` con cabecera `X-Package-Sha256` verificable. |
| | `GET` / `POST /v1/stats/trips` | Agregaciones `daily`/`weekly`/`monthly`/`annual` por vehículo y tipo de vía sin juicios al conductor. |
| | `POST /v1/ai/fusion` | Fusión de 5 fuentes (`VISUAL_AI`, `OPEN_MAP`/`OFFICIAL`, `COMMUNITY`, `INFERRED`, `UNVERIFIED`). |
| | `POST /v1/obd/parse` | Parser ELM327 solo lectura (`010D`, `010C`, `0105`, `012F`, `0142`); rechaza escritura con `422 OBD_READ_ONLY_VIOLATION`. |
| | `GET /v1/stream/events?bbox=minLon,minLat,maxLon,maxLat` | Stream SSE (`text/event-stream`) filtrado por `bbox` (soporta `once=1` para lectura finita). |
| **Ingesta y RGPD** | `POST /v1/ingest/datex2`, `/v1/ingest/aemet`, `/v1/ingest/osm` | Ingesta en caliente de XML DATEX II v3.7, CAP v1.2 y Overpass JSON. |
| | `GET /v1/privacy/export?user_id=..`, `POST /v1/privacy/erase` | Exportación portable (`Art. 15/20 RGPD`) y supresión/anonimización (`Art. 17 RGPD`). |

### 3.1 Ejemplos verificados (`curl` y PowerShell)

**Arranque local en modo referencia o modo real:**
```bash
# Modo referencia sintética (determinista, sin red)
PYTHONPATH=backend python -m roadguard_api.server --host 127.0.0.1 --port 8000 --db backend/roadguard_dev.sqlite3

# Modo real con fuentes abiertas en línea (online_sources.py)
PYTHONPATH=backend python -m roadguard_api.server --host 127.0.0.1 --port 8000 --db backend/roadguard_real.sqlite3 --real-data
```

**Consulta de radares vs. cámaras y comparativa de rutas en `curl`:**
```bash
curl -s "http://127.0.0.1:8000/v1/enforcement/nearby?lat=40.46480&lon=-3.69950&radius_m=1500&bearing=90&country=ES&device_category=CAMERA"

curl -s -X POST http://127.0.0.1:8000/v1/routes/compare \
  -H "Content-Type: application/json" \
  -d '{"origin":{"lat":40.45100,"lon":-3.73600},"destination":{"lat":40.47300,"lon":-3.68120},"vehicle":{"vehicle_type":"TRUCK","height_m":4.1,"weight_t":18.0,"zbe_badge":"C"}}'
```

**Descarga offline verificada SHA-256 y exportación RGPD en PowerShell:**
```powershell
$regions = Invoke-RestMethod "http://127.0.0.1:8000/v1/offline/regions"
$md = $regions.regions | Where-Object { $_.region_code -eq "ES-MD" }
Invoke-WebRequest "http://127.0.0.1:8000/v1/offline/regions/ES-MD/download" -OutFile "es-md.rgpkg.json.gz"
(Get-FileHash "es-md.rgpkg.json.gz" -Algorithm SHA256).Hash.ToLowerInvariant() -eq $md.sha256_checksum

Invoke-RestMethod "http://127.0.0.1:8000/v1/privacy/export?user_id=conductor-qa-1" | ConvertTo-Json -Depth 5
```
