# 02 · Navegación GPS y Motor Espacial

> **Navegación:** [Inicio](Home) · **02 · Navegación GPS y Motor Espacial** · [03 · Radar Intelligence y Señalización DGT](03-Radar-Intelligence-y-Senalizacion-DGT) · [07 · Android, Android Auto y Watchdog](07-Android-Android-Auto-y-Watchdog)

Esta página documenta la ingeniería espacial, el cálculo de límites de velocidad con política anti-invención, el seguimiento giro a giro, el enrutamiento multimodal con restricciones físicas/ZBE y la gestión de paquetes regionales offline en **ROADGUARD GPS**.

---

## 1. Arquitectura Dual del Motor Espacial (Cliente + Backend)

La lógica crítica de filtrado espacial opera de forma autónoma en el dispositivo —sin depender de conectividad de red— dentro del módulo puro Kotlin **`:core-navigation`** (`com.roadguard.core`), manteniendo paridad matemática con el servicio backend Python en `backend/roadguard_api/spatial.py`.

```mermaid
flowchart LR
    GPS["Posición GNSS + Rumbo + Velocidad"] --> RouteCheck{"¿Ruta activa?"}
    RouteCheck -- "Sí" --> PolyProj["SpatialMath.projectOntoPolyline()"]
    RouteCheck -- "No" --> HeadProj["SpatialMath.projectOntoHeadingVector()"]
    PolyProj --> Corridor["Filtro corredor lateral (15 m autovía / 22 m urbano)"]
    HeadProj --> Corridor
    Corridor --> Bearing["Filtro angular (35° recto / 45° curva) si v >= 8 km/h"]
    Bearing --> Geo["Cumplimiento geo-legal (ES / FR / DE / CH)"]
    Geo --> Dedup["Deduplicación (85 m) + Cooldown (20 s)"]
    Dedup --> Priority["Cola de prioridad 1..4 -> UI + TTS"]
```

---

## 2. Geodesia y Filtrado Anti-Paralelas (`SpatialMath` y `AlertFilterEngine`)

Uno de los principales problemas de los avisadores convencionales en España (vías de servicio de la M-30, A-2, calzadas laterales o pasos inferiores/superiores) son los **falsos positivos de carreteras paralelas y sentido contrario**. ROADGUARD GPS lo resuelve combinando proyección geométrica y comparación direccional.

### 2.1 Primitivas Geodésicas (`SpatialMath` y `spatial.py`)

Tanto `SpatialMath.kt` (`EARTH_RADIUS_METERS = 6_371_000.0`) como `spatial.py` (`EARTH_RADIUS_M = 6_371_000.0`) implementan exactamente las mismas funciones matemáticas:

| Función Kotlin (`SpatialMath`) | Equivalente Python (`spatial.py`) | Propósito |
| :--- | :--- | :--- |
| `haversineMeters(a, b)` | `haversine_meters(lat1, lon1, lat2, lon2)` | Distancia esférica exacta sobre radio terrestre medio. |
| `initialBearingDegrees(from, to)` | `initial_bearing_degrees(...)` | Azimut geodésico inicial normalizado a `[0°, 360°)`. |
| `angularDifferenceDegrees(a, b)` | `angular_diff_degrees(a, b)` | Diferencia angular mínima circular en `[0°, 180°]`. |
| `distancePointToSegmentMeters(...)` | `point_to_segment_distance_meters(...)` | Proyección ortogonal local en plano tangente equirectangular con parámetro `t in [0, 1]`. |
| `projectOntoPolyline(point, polyline)` | `lateral_offset_meters(...)` | Distancia lateral perpendicular mínima, distancia acumulada sobre la traza (`alongRouteMeters`) e índice de segmento. |
| `projectOntoHeadingVector(...)` | `is_in_corridor(...)` | Proyección hacia delante/lateral respecto al rumbo actual cuando no existe ruta guiada. |

### 2.2 Reglas del Filtro Espacial (`AlertFilterEngine`)

Las constantes operativas verificadas en `AlertFilterEngine.kt` garantizan precisión estricta en entornos complejos:

- **Corredor lateral según perfil de vía (`maxLateralCorridorMeters`):**
  - `RoadProfile.MOTORWAY` y `RoadProfile.DUAL_CARRIAGEWAY`: **`15.0 m`** (evita captar vías de servicio paralelas o enlaces adyacentes).
  - `RoadProfile.URBAN`, `CONVENTIONAL`, `NIGHT` y `CUSTOM`: **`22.0 m`**.
  - Distancia máxima para considerar el vehículo anclado sobre la polilínea de ruta: `MAX_VEHICLE_ON_ROUTE_METERS = 45.0 m`.
  - En consultas espaciales del backend (`spatial.py -> is_in_corridor`), los valores por defecto configurables son `radius_m = 1500.0 m`, `max_lateral_m = 35.0 m` y `max_bearing_diff_deg = 45.0°`.
- **Comparación angular anti-sentido contrario:**
  - Tolerancia estándar: `MAX_BEARING_DIFF_DEGREES = 35.0°`.
  - Tolerancia ampliada en tramos curvos: `MAX_BEARING_DIFF_WITH_CURVE_DEGREES = 45.0°`.
  - El filtro direccional exige movimiento fiable (`MIN_SPEED_FOR_RELIABLE_BEARING_KMH = 8 km/h`) para evitar saltos por deriva GNSS en parado.
  - Los elementos marcados con `bidirectional = true` se evalúan en ambos sentidos.
- **Calidad mínima de fuentes no oficiales:** `MIN_NON_OFFICIAL_CONFIDENCE = 0.40`.
- **Anti-duplicados y cooldown:**
  - Agrupación espacial anti-duplicados: `DEDUP_CLUSTER_RADIUS_METERS = 85.0 m` (evita doble aviso cuando coexisten una señal OSM y una detección visual o comunitaria en el mismo punto).
  - Cooldown mínimo configurable por defecto: `minCooldownSeconds = 20 s` en `AlertPreferences`.
- **Distancias de aviso configurables y modo `AUTO`:**
  - Distancias fijas permitidas (`ALLOWED_DISTANCES_METERS`): `100`, `150`, `250`, `300`, `500`, `750`, `1000`, `1500`, `2000` metros.
  - Modo **`AUTO`** en cliente (`resolveAlertDistanceMeters`): calcula la distancia en función de la velocidad instantánea y el tiempo de anticipación del perfil (`MOTORWAY = 17 s`, `DUAL_CARRIAGEWAY = 16 s`, `NIGHT = 15 s`, `CONVENTIONAL / CUSTOM = 14 s`, `URBAN = 12 s`), acotada en el rango **`[150.0, 1200.0] m`**.
  - Equivalente backend (`auto_alert_distance_meters` en `spatial.py`): `clamp(round(150.0 + speed_kmh * 6.0), 200, 1200)`.
- **Priorización en 4 niveles (`AlertPriority`):**
  1. `CRITICAL_NAV_HAZARD` (peligros inmediatos y alertas críticas de navegación).
  2. `RELEVANT_SIGN` (`STOP`, `GIVE_WAY`, `PEDESTRIAN_CROSSING`, `TRAFFIC_LIGHT`).
  3. `RADAR_AND_SPEED` (radares y excesos sobre el umbral configurado).
  4. `SECONDARY_INFO` (información contextual secundaria).

### 2.3 Anticipación Geométrica (`RoadGuardPredictEngine`)

Como complemento a la señalización registrada, `RoadGuardPredictEngine` (`:core-navigation`) analiza la geometría por delante sin inventar datos inexistentes:

- **Curvatura de Menger sobre 3 `GeoPoint` consecutivos (`mengerCurvatureRadiusMeters`):**
  - Segmento mínimo evaluable: `MIN_CURVE_SEGMENT_METERS = 5.0 m`.
  - Curva pronunciada: `SHARP_CURVE_RADIUS_METERS = 180.0 m`.
  - Curva muy pronunciada: `VERY_SHARP_CURVE_RADIUS_METERS = 85.0 m`.
- **Pendientes por altimetría (`computeSlopePercent`):** detecta desniveles a partir de `MIN_STEEP_GRADE_PERCENT = 6.0 %`, descartando errores GNSS por encima de `MAX_PLAUSIBLE_GRADE_PERCENT = 25.0 %`.
- **Transiciones de velocidad y entorno:** detecta caídas bruscas de límite (`SPEED_DROP_TRANSITION_KMH = 20 km/h`) y mantiene ventana de deduplicación geométrica `DEDUP_WINDOW_METERS = 110.0 m`.

---

## 3. Evaluación de Límites de Velocidad (`SpeedLimitEvaluator`)

Tanto `SpeedLimitEvaluator.kt` como `evaluate_speed_limit()` (`spatial.py`) aplican de forma estricta la regla **anti-invención (`RV-01`)**:

### 3.1 Taxonomía de Límites (`SpeedLimitKind`)

| Tipo (`SpeedLimitKind`) | Prioridad de resolución | Significado |
| :--- | :---: | :--- |
| `TEMPORARY` | 1 (máxima) | Limitación temporal por obras (`ES:P-18`) o incidencia SRTI. |
| `VARIABLE` | 2 | Límite dinámico en panel de mensaje variable (DGT/SCT/DT-GV). |
| `SPECIFIC` | 3 | Señal vertical explícita en vía (`ES:R-301:<kmh>` o `maxspeed` numérico). |
| `GENERAL` | 4 | Límite genérico de tramo solo cuando está verificado estructuralmente. |
| `UNKNOWN` | — | **Ausencia de dato fiable:** el sistema devuelve `limitKmh = null`, muestra `--` en el velocímetro y **jamás inventa un límite numérico**. |

La resolución de múltiples fuentes superpuestas se realiza mediante `SpeedLimitEvaluator.resolveHighestPriorityLimit()` con el orden `TEMPORARY > VARIABLE > SPECIFIC > GENERAL > UNKNOWN`.

### 3.2 Márgenes de Alerta e Histéresis

- **Márgenes permitidos (`ALLOWED_MARGINS_KMH` / `ALLOWED_SPEED_MARGINS_KMH`):** `0`, `3`, `5`, `10`, `15` km/h (valor por defecto en `AlertPreferences`: `5 km/h`).
- **Histéresis (`DEFAULT_HYSTERESIS_KMH = 2 km/h`):** una vez activada la alerta de exceso (`currentSpeedKmh > limitKmh + marginKmh`), no se desactiva hasta que la velocidad descienda por debajo de `(limitKmh + marginKmh) - 2`, evitando avisos intermitentes al rodar justo en el umbral.

---

## 4. Seguimiento Giro a Giro y Motor de Rutas

### 4.1 `TurnByTurnTracker` (`:core-navigation`)

Responsable del guiado activo en Android y Android Auto:
- Modela los pasos de ruta (`RouteStep`, `ManeuverType`) incluyendo salida de glorietas y guía de carriles.
- Calcula progreso hacia la próxima maniobra (`TurnByTurnProgress`), distancia restante y tiempo estimado.
- Detecta desvío lateral fuera de ruta por encima de **`DEFAULT_OFF_ROUTE_THRESHOLD_METERS = 45.0 m`** y solicita recálculo automático respetando un cooldown mínimo **`DEFAULT_RECALC_COOLDOWN_MS = 8_000 ms`**.

### 4.2 Router A* / Dijkstra con Restricciones Físicas y ZBE (`RoadGraphRouter`)

Implementado en `backend/roadguard_api/routing_engine.py`, calcula y compara rutas considerando restricciones reales del vehículo (`VehicleConstraints` en backend y `VehicleProfile` en `:core-navigation`):

- **Perfiles soportados:** `CAR`, `MOTORCYCLE`, `VAN` (cliente), `CAMPER` (backend), `TRUCK`, `BICYCLE` (cliente).
- **Modos de optimización:** `FASTEST`, `SHORTEST`, `EFFICIENT`, `NO_TOLLS`.
- **Filtros de arco (`_edge_allowed`):**
  - Bloqueo por preferencias del conductor: `TOLL`, `MOTORWAY`, `FERRY`.
  - Restricciones dimensionales y de masa: `MAXHEIGHT` (`height_m`), `MAXWIDTH` (`width_m`), `MAXWEIGHT` (`weight_t`).
  - Acceso a **Zonas de Bajas Emisiones (`ZBE`):** compara la jerarquía de distintivo `ZBE_BADGE_RANK` (`NONE: 0`, `B: 1`, `C: 2`, `ECO: 3`, `0/ZERO: 4`) y respeta `avoid_restricted_zbe`.
  - Cortes de vía (`ROAD_CLOSURE`): aplica penalización de **`86_400 s`** (equivalente a bloqueo práctico salvo única salida).
- **Salida enriquecida y transparente:**
  - Maniobras tipadas (`DEPART`, `ROUNDABOUT`, `MERGE`, `TUNNEL`, `TURN_RIGHT`, `TURN_LEFT`, `CONTINUE`, `ARRIVE`) con `lanes_count` y `recommended_lanes`.
  - Estimación energética (`energy_estimate`) marcada explícitamente con **`is_estimated = True`**.
  - Etiquetado de cobertura cartográfica (`map_quality`: `VERIFIED_REFERENCE_CORRIDOR` o `PARTIAL_OSM_WITH_GAPS`).

### 4.3 Adaptador de Producción `ValhallaAdapter`

Para despliegues con motor vectorial externo sobre cartografía OpenStreetMap de España completa, `ValhallaAdapter` (`routing_engine.py`) conecta con el servicio definido en `ROADGUARD_VALHALLA_URL` (`POST /route`), traduciendo perfiles a costing de Valhalla (`auto`, `motorcycle`, `truck`), respetando exclusiones de peajes/autopistas/ferris y solicitando instrucciones nativas en español (`directions_options.language = "es-ES"`).

---

## 5. Cartografía y Paquetes Regionales Offline (CC.AA.)

El funcionamiento sin cobertura (túneles, puertos de montaña, zonas rurales) se apoya en paquetes descargables por comunidad autónoma o red nacional completa:

### 5.1 Catálogo Regional (`SPANISH_OFFLINE_REGIONS`)

Definido en `backend/roadguard_api/offline_manager.py` (y espejo local inicial en `OfflineRegionsRepository.DEFAULT_SPAIN_REGIONS`):

- `ES-MD` — Comunidad de Madrid
- `ES-CT` — Cataluña (incluye catálogo SCT)
- `ES-AN` — Andalucía
- `ES-PV` — País Vasco / Euskadi (incluye DT-GV CC BY)
- `ES-VC` — Comunidad Valenciana
- `ES-GA` — Galicia
- `ES-ALL` — España Completa (Red Estatal + CCAA)

### 5.2 Empaquetado Determinista e Integridad `SHA-256`

1. **Generación en servidor (`OfflinePackageBuilder`):** filtra por *bounding box* señales, puntos de control autorizados (`RADAR`, `CAMERA`, `CONTROL` — nunca controles policiales prohibidos), POIs y nodos/aristas de red viaria. Serializa en JSON determinista (`sort_keys=True`) y comprime con `gzip.compress(raw_json, compresslevel=6, mtime=0)`, calculando el resumen criptográfico `hashlib.sha256(gz_bytes).hexdigest()`.
2. **Distribución HTTP (`server.py`):** el endpoint `GET /v1/offline/regions/{region_code}/download` entrega el binario con `Content-Type: application/gzip` y las cabeceras `X-Package-Sha256` y `X-Package-Version`.
3. **Verificación atómica en Android (`OfflineRegionsRepository`):** descarga a un archivo temporal (`<regionId>.pmtiles.tmp`), calcula el hash `SHA-256` local, lo contrasta contra el checksum esperado y solo tras validar integridad (`sha256Verified = true`) promueve el paquete definitivo (`<regionId>.pmtiles`). En ausencia de servidor remoto de teselas durante desarrollo MVP, genera explícitamente un manifiesto DEMO local verificado marcado con `isDemoPackage = true`.

---

> **Siguiente lectura recomendada:** [03 · Radar Intelligence y Señalización DGT](03-Radar-Intelligence-y-Senalizacion-DGT) · [07 · Android, Android Auto y Watchdog](07-Android-Android-Auto-y-Watchdog)
