# 03 · Radar Intelligence y Señalización DGT

> **Navegación:** [Inicio](Home) · [02 · Navegación GPS y Motor Espacial](02-Navegacion-GPS-y-Motor-Espacial) · **03 · Radar Intelligence y Señalización DGT** · [07 · Android, Android Auto y Watchdog](07-Android-Android-Auto-y-Watchdog)

Esta página detalla la taxonomía estricta de dispositivos de control vial, la procedencia y puntuación de confianza de las fuentes oficiales españolas y abiertas, el catálogo de señalización `ES:*` y ZBE, y el motor de cumplimiento geo-legal transfronterizo.

---

## 1. Taxonomía Estricta: `RADAR` vs `CAMERA` vs `CONTROL`

En **ROADGUARD GPS** está terminantemente prohibido mezclar cámaras de vigilancia o gestión de tráfico con cinemómetros sancionadores. El modelo (`backend/roadguard_api/models.py` y `RoadModels.kt` en `:core-navigation`) separa tres categorías disjuntas (`EnforcementCategory`):

| Categoría (`EnforcementCategory`) | Subtipos en Backend (`EnforcementSubtype`) | Regla de Límite y Aviso |
| :--- | :--- | :--- |
| **`RADAR`** *(Cinemómetros)* | `RADAR_FIXED`, `RADAR_SECTION_START`, `RADAR_SECTION_END`, `RADAR_RED_LIGHT`, `RADAR_MOBILE_REPORTED` | Asociados a control de velocidad o semáforo foto-rojo. Conservan el límite verificado de la vía (`UNKNOWN` si no consta en fuente fiable). |
| **`CAMERA`** *(Cámaras no cinemómetricas)* | `CAMERA_TRAFFIC_DGT`, `CAMERA_SEATBELT_PHONE`, `CAMERA_OCR_ZBE` | En `parse_datex2_xml` (`datex2_parser.py`) reciben **siempre `speed_limit_kmh = None`**. Se etiquetan de forma diferenciada y jamás se anuncian como radar de velocidad. |
| **`CONTROL`** *(Puntos de control normativo)* | `CONTROL_ZBE_BOUNDARY`, `CONTROL_WEIGHT_ADR` | Control de acceso medioambiental (ZBE) o control técnico de peso/ADR. |

### 1.1 Restricción Ética y Legal en Reportes Comunitarios (`art. 13.6 LTSV` / `LO 4/2015`)

El sistema **prohíbe explícitamente** crear, almacenar o difundir alertas de controles policiales, alcoholemia o drogas (`FORBIDDEN_REPORT_CATEGORIES` en `models.py`):
- `ALCOHOL_CHECKPOINT` (bloqueado)
- `DRUG_CHECKPOINT` (bloqueado)
- `POLICE_CONTROL` (bloqueado)

Solo se admiten avisos orientados a seguridad vial y fluidez (`MOBILE_RADAR`, `ACCIDENT`, `ROADWORK`, `CONGESTION`, entre otros permitidos en `ALLOWED_COMMUNITY_REPORT_CATEGORIES`), con límites anti-spam (`MAX_REPORTS_PER_10MIN = 3`, deduplicación en `DUPLICATE_RADIUS_M = 120.0 m` y `DUPLICATE_BEARING_DIFF_DEG = 45.0°`).

---

## 2. Transparencia Epistémica: Fuentes, Estados y Trust Engine

Todo elemento vial transporta obligatoriamente su origen y estado de verificación sin ocultarlos al usuario:

### 2.1 Categorías de Origen y Estados de Verificación

| Concepto | Valores en `:core-navigation` (`RoadModels.kt`) | Valores en Backend (`models.py`) | Significado operativo |
| :--- | :--- | :--- | :--- |
| **Origen (`SourceKind` / `SourceCategory`)** | `OFFICIAL`, `OPEN_MAP`, `COMMUNITY`, `INFERRED`, `VISUAL_AI` | `OFFICIAL`, `OPEN_MAP`, `COMMUNITY`, `INFERRED`, `VISUAL_AI` | Separa datos oficiales (DGT/SCT/DT-GV/AEMET), cartografía abierta (OSM), comunidad, predicción (`ROADGUARD PREDICT`) y visión local (`ROAD AI`). |
| **Estado (`VerificationState` / `VerificationStatus`)** | `CONFIRMED`, `PENDING`, `INFERRED` | `VERIFIED`, `PENDING`, `DISPUTED`, `EXPIRED`, `REJECTED` | Indica si el elemento supera el umbral de confianza, espera confirmación o corresponde a una inferencia geométrica/estadística. |

### 2.2 Fuentes Oficiales y Abiertas Integradas (`docs/07_evaluacion_fuentes_senalizacion.md`)

1. **DGT NAP (`nap.dgt.es` — DATEX II v3.7):** `parse_datex2_xml` procesa `measurementSiteRecord` (separando `RADAR_*` de `CAMERA_*`) y `situationRecord` (incidencias SRTI: `ROADWORK`, `CONGESTION`, `ACCIDENT`, `OBSTACLE`, `WEATHER_AEMET`, `ROAD_CLOSURE`).
2. **Servei Català de Trànsit (SCT) y Dirección de Tráfico del Gobierno Vasco (DT-GV `CC BY`):** fuentes autonómicas con competencia transferida en tráfico en Cataluña y Euskadi para evitar desactualización frente a la red estatal DGT.
3. **OpenStreetMap España (`ODbL 1.0`):** señalización vertical `traffic_sign=ES:*`, límites `maxspeed` e infraestructura vial.
4. **AEMET OpenData (CAP v1.2) y Ordenanzas ZBE Municipales:** meteorología adversa y zonas de bajas emisiones locales.

### 2.3 Fórmula del Motor de Confianza (`trust_engine.py`)

La confianza compuesta se calcula mediante combinación convexa de **7 factores** protegidos por una **compuerta de veto `V_gate`**:

$$C = V_{\text{gate}} \times \left( 0.28 F_{\text{source}} + 0.16 F_{\text{age}} + 0.16 F_{\text{conf}} + 0.12 F_{\text{map}} + 0.12 F_{\text{dir}} + 0.08 F_{\text{valid}} + 0.08 F_{\text{hist}} \right)$$

- **Pesos base:** `OFFICIAL` parte de `F_source = 0.95`, `OPEN_MAP = 0.82`, `VISUAL_AI = 0.65` (con `>= 3` fotogramas coherentes, `0.45` si `< 3`), `INFERRED = 0.45`, y `COMMUNITY = 0.35 + 0.35 * reputación`.
- **Decaimiento temporal (`F_age`):** semivida de `45 min` (`2700 s`) para reportes efímeros, `30 min` (`1800 s`) para SRTI sin refresco y `365 días` para señalización y radares fijos.
- **Compuerta de veto (`V_gate`):** si `F_valid == 0.0` (caducado, inactivo o fuera de horario) o `F_dir == 0.0` (sentido contrario), `V_gate = 0` y el elemento queda rechazado o expirado automáticamente.
- **Umbrales de estado (`evaluate_trust`):**
  - `C >= 0.800` → **`VERIFIED`**
  - `0.550 <= C < 0.800` → **`PENDING`**
  - `0.300 <= C < 0.550` → **`DISPUTED`**
  - `C < 0.300` → **`EXPIRED`** / **`REJECTED`**

---

## 3. Catálogo de Señalización Española (`ES:R-*`, `ES:P-*`, `ES:S-*`) y ZBE

El normalizador `normalize_osm_traffic_signs()` (`backend/roadguard_api/datex2_parser.py`) y el clasificador local `RoadObjectClass` (`android/road-ai/.../RoadAiModels.kt`) estandarizan la señalización española conforme al Reglamento General de Circulación (RGC):

### 3.1 Señales Normalizadas y Clases Soportadas

| Código RGC / OSM | Familia | Significado | Categoría en `:core-navigation` | Categoría en Backend (`models.py`) | Tratamiento especial |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **`ES:R-2`** | Prioridad | Detención obligatoria (STOP) | `STOP` | `PRIORITY` | Prioridad alta (`RELEVANT_SIGN`). |
| **`ES:R-1`** | Prioridad | Ceda el paso | `GIVE_WAY` | `PRIORITY` | Prioridad alta (`RELEVANT_SIGN`). |
| **`ES:R-301:<kmh>`** | Prohibición / Velocidad | Velocidad máxima permitida (`5..130` km/h en parser; `30..120` en `RoadAiModels`) | `SPEED_LIMIT` | `SPEED_LIMIT` | Asigna `SpeedLimitKind.SPECIFIC`. |
| **`ES:R-100`** | Prohibición | Circulación prohibida | `DANGER` / `OTHER` | `PROHIBITION` | Restricción de paso en mapa. |
| **`ES:P-3`** | Peligro | Semáforos | `TRAFFIC_LIGHT` | `TRAFFIC_LIGHT` | Aviso anticipado de intersección semaforizada. |
| **`ES:P-18`** | Peligro | Obras en la calzada | `DANGER` | `WARNING` | Marca automáticamente `SpeedLimitKind.TEMPORARY`. |
| **`ES:P-20`** | Peligro | Peligro por paso de peatones | `PEDESTRIAN_CROSSING` | `PEDESTRIAN` | Protección de usuarios vulnerables. |
| **`ES:S-13`** | Indicación | Situación de paso para peatones | `PEDESTRIAN_CROSSING` | `PEDESTRIAN` | Paso de peatones señalizado. |
| **`ES:S-17`** | Indicación | Estacionamiento | `OTHER` | `INDICATION` | Información de aparcamiento. |

Cuando OSM carece de etiqueta `traffic_sign=ES:*`, `datex2_parser.py` aplica inferencia estructural acotada sobre etiquetas `highway=*`:
- `highway=stop` → `ES:R-2` (`PRIORITY`)
- `highway=give_way` → `ES:R-1` (`PRIORITY`)
- `highway=traffic_signals` → `ES:P-3` (`TRAFFIC_LIGHT`)
- `highway=crossing` → `ES:S-13` (`PEDESTRIAN`)

Si `maxspeed` contiene valores genéricos sin cifra (`es:urban`, `es:rural`, `es:motorway`), `_parse_numeric_maxspeed` devuelve **`SpeedLimitKind.UNKNOWN`** (`speed_limit_kmh = None`) en cumplimiento estricto de la regla `RV-01`.

### 3.2 Distintivos Ambientales ZBE (DGT)

El acceso a Zonas de Bajas Emisiones utiliza la jerarquía `ZbeBadge` (`VehicleProfileModels.kt`) y `ZBE_BADGE_RANK` (`routing_engine.py`):

| Distintivo DGT | Enum `ZbeBadge` | Rango numérico (`rank`) | Uso en evaluación de ruta |
| :--- | :---: | :---: | :--- |
| **0 Emisiones** | `ZERO` | `4` | Acceso permitido a todas las ZBE evaluadas. |
| **ECO** | `ECO` | `3` | Permite acceso cuando `required <= ECO`. |
| **C** | `C` | `2` | Permite acceso cuando `required <= C`. |
| **B** | `B` | `1` | Sujeto a restricciones municipales de nivel B. |
| **Sin distintivo** | `NONE` | `0` | Bloqueado o advertido ante zonas ZBE activas. |

Si una ordenanza ZBE carece de vigencia temporal verificada (`valid_from` / `valid_to`), se marca como `PENDING_VERIFICATION` y se insta al conductor a verificar la señalización física de acceso.

---

## 4. Cumplimiento Geo-Legal Transfronterizo (`ES`, `FR`, `DE`, `CH`)

Tanto el backend (`_apply_geo_compliance` en `backend/roadguard_api/storage.py`) como el cliente Android (`AlertFilterEngine` con `GeoCountry`) adaptan automáticamente la visibilidad de radares según la jurisdicción:

| País (`GeoCountry`) | Modo (`compliance_mode`) | Comportamiento verificado en código | Base normativa |
| :--- | :--- | :--- | :--- |
| **`ES` — España** | `ES_AVISADOR_LEGAL` | Aviso puntual legal de radares fijos/tramo/semáforo con señalización de límite y recuerdo permanente de prevalencia de la señal física. | Art. 13.6 LTSV · Art. 18 RGC |
| **`FR` — Francia** | `FR_ZONES_DE_DANGER` | **Suprime el pin exacto (`exact_pin_suppressed = True`)**: aplica perturbación determinista SHA-256 sobre las coordenadas y reemplaza el radar puntual (`FR_ZONE_DE_DANGER`) por una zona amplia (`zone_radius_m`: `300 m` si límite `<= 50`, `2000 m` si `<= 90`, `4000 m` si `> 90`). | *Décret n° 2012-3* |
| **`DE` — Alemania** | `DE_DISABLED_STVO_23_1C` | **Desactiva automáticamente todas las alertas de radares** (`alerts_disabled = True`, lista de radares vacía). | *StVO § 23 Abs. 1c* |
| **`CH` — Suiza** | `CH_PURGED_SVG_57B` | **Desactiva y purga la capa de radares** (`alerts_disabled = True`, `purged = True`, lista vacía). | *SVG Art. 57b* |

---

> **Siguiente lectura recomendada:** [02 · Navegación GPS y Motor Espacial](02-Navegacion-GPS-y-Motor-Espacial) · [07 · Android, Android Auto y Watchdog](07-Android-Android-Auto-y-Watchdog)
