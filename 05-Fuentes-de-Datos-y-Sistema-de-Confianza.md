# Fuentes de Datos y Sistema de Confianza — ROADGUARD GPS

Navegación Wiki: [Inicio](Home) · [Arquitectura y Módulos](01-Arquitectura-y-Modulos) · **Fuentes de Datos y Sistema de Confianza** · [Modelo de Datos y Referencia API](06-Modelo-de-Datos-y-Referencia-API)

---

## 1. Evaluación de fuentes de tráfico y señalización en España

ROADGUARD GPS distingue de forma estricta cinco categorías de origen en [models.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/models.py) (`SourceCategory`): `OFFICIAL`, `OPEN_MAP`, `COMMUNITY`, `INFERRED` y `VISUAL_AI`, preservando siempre su atribución, licencia y frescura ([07_evaluacion_fuentes_senalizacion.md](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/07_evaluacion_fuentes_senalizacion.md)).

| Fuente | Categoría | Formato / Protocolo | Cobertura y alcance | Licencia y atribución | Fortalezas y limitaciones reales |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DGT Punto de Acceso Nacional (`nap.dgt.es`)** | `OFFICIAL` | XML **DATEX II v3.7** (`HTTP pull`) | Red viaria estatal (excluye Cataluña y País Vasco en competencias transferidas): radares fijos, tramos **INVIVE**, incidencias **SRTI** (Reglamento UE 886/2013), PMV, cámaras, ZBE y puntos de recarga. | *Licence and Free of charge* bajo aviso legal DGT | Máxima autoridad oficial. Separa radares de cámaras CCTV/cinturón; no publica radares móviles aleatorios ni garantiza ocupación en vivo en todos los cargadores. |
| **Servei Català de Trànsit (`SCT`)** | `OFFICIAL` | XML **DATEX II** vía NAP (`nap.dgt.es/datex2/sct/...`) | Red viaria de **Cataluña** | Metadatos NAP sin contrato específico bajo marco europeo ITS | Indispensable para cobertura oficial autonómica en Cataluña. |
| **Dirección de Tráfico del Gobierno Vasco (`DT-GV` / Trafikoa)** | `OFFICIAL` | XML **DATEX II** vía NAP (`nap.dgt.es/datex2/dt-gv/...`) | Red viaria de **Euskadi** | **Creative Commons Attribution (`CC BY`)** | Fuente oficial abierta autonómica con atribución explícita al Gobierno Vasco / Trafikoa. |
| **AEMET OpenData (`opendata.aemet.es`)** | `OFFICIAL` | API REST en 2 pasos; Meteoalerta en `.tar.gz` con XML **CAP v1.2** | Todo el territorio nacional por zonas Meteoalerta | Ley 18/2015 RISP — atribución obligatoria a **AEMET** | Avisos oficiales de nieve, hielo, niebla, lluvia o viento; granularidad comarcal/zonal cruzada con corredores viales. |
| **OpenStreetMap España (`OSM`)** | `OPEN_MAP` | `.osm.pbf` / Overpass JSON / OSM API v0.6 (`traffic_sign=ES:*`, `maxspeed=*`, `highway=*`) | Todo el territorio español | **ODbL 1.0** — `© OpenStreetMap contributors` | Amplia cobertura de `ES:R-301:*`, `ES:R-100`, `ES:R-2`, `ES:R-1`, `ES:P-3`, `ES:S-13`, `ES:P-20`, `ES:P-18`, `ES:S-17`. Posibles lagunas de `maxheight`/`maxweight` o `maxspeed` en vías rurales secundarias. |
| **BOE y Ordenanzas Municipales ZBE** | `OFFICIAL` | Legislación estatal (`RDL 6/2015`, `RD 1428/2003`, `LO 4/2015`) y ordenanzas locales | Red nacional y municipios con ZBE (> 50.000 hab.) | Normativa pública oficial | Define catálogo oficial de señales, reglas ZBE y prohibición legal de difundir controles policiales. Alta fragmentación y moratorias frecuentes en ZBE locales. |
| **Comunidad ROADGUARD** | `COMMUNITY` | Reportes y confirmaciones REST con `Idempotency-Key` | Zonas transitadas por usuarios | Uso interno anonimizado | Gran frescura ante accidentes recientes u obstáculos; requiere filtrado anti-spam y validación de confianza. |
| **ROAD AI (Fase 5)** | `VISUAL_AI` | Inferencia local en dispositivo (**LiteRT** + **CameraX**) | Corredor frontal activo | Solo metadato estructurado si el usuario consiente (cero vídeo) | Detecta señales temporales de obra (`ES:P-18`, `ES:R-301-*`) no cartografiadas aún; vulnerable a lluvia, noche o lecturas de vías paralelas. |

---

## 2. Conectores opcionales en modo real (`--real-data` / `online_sources.py`)

Por defecto, tanto las pruebas automatizadas como el arranque estándar usan el catálogo sintético controlado (`is_demo_reference: true`, `synthetic: true` en [spain_reference_catalog.json](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/data/spain_reference_catalog.json)) para garantizar determinismo sin red.

Al arrancar el servidor con `--real-data` o `ROADGUARD_REAL_DATA=1`, [online_sources.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/online_sources.py) habilita conectores en línea hacia fuentes abiertas reales, **degradando de forma segura a vacío o `None` si la fuente no responde (nunca inventando datos)**:

1. **Nominatim (`nominatim.openstreetmap.org/search`):** Geocodificación real limitada a España (`countrycodes=es`, `accept-language=es`, *rate limiting* mínimo de `1.1 s` entre llamadas y caché en memoria con TTL de `600 s`).
2. **OSRM público (`router.project-osrm.org/route/v1/driving`):** Cálculo real de rutas sobre OSM con instrucciones traducidas al castellano y advertencias explícitas de tráfico libre y peajes no verificados.
3. **API OSM v0.6 y Overpass (`api.openstreetmap.org/api/0.6/map` + servidores Overpass públicos):** Obtención en vivo de señales (`ES:R-2`, `ES:R-1`, `ES:S-13`, `ES:R-301`, `ES:P-*`), `maxspeed` en vías cercanas y servicios/POIs (`fuel`, `parking`, `charging_station`, `services`, `rest_area`) manteniendo siempre `fuel_price_eur_l = None` y `available_spots = None`.
4. **Feed abierto de radares anunciados (`geiserx.github.io/radares-anunciados-ha/feed.geojson`):** Sincronización de radares fijos, de tramo y remolque procedentes de publicaciones abiertas (DGT, SCT, DT-GV/Trafikoa y ayuntamientos activos), sin inventar pines ocultos ni controles policiales.

---

## 3. Fórmula exacta del Sistema de Confianza (`trust_engine.py` — Parte 22.2)

Implementada de forma exacta en [trust_engine.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/trust_engine.py) y documentada en [07_evaluacion_fuentes_senalizacion.md](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/07_evaluacion_fuentes_senalizacion.md).

### 3.1 Los 7 factores normalizados ($F_i \in [0, 1]$)

1. **Fiabilidad de la fuente ($F_{\text{source}}$):**
   - `OFFICIAL`: `0.95` · `OPEN_MAP`: `0.82` · `VISUAL_AI`: `0.65` ($\ge 3$ fotogramas; `0.45` si $< 3$) · `INFERRED`: `0.45`
   - `COMMUNITY`: $F_{\text{source}} = 0.35 + 0.35 \cdot \text{clamp}(r_u, 0, 1)$
2. **Antigüedad / decaimiento temporal ($F_{\text{age}}$):**
   $$F_{\text{age}} = \exp\left(-\ln(2) \cdot \frac{\Delta t}{T_{1/2}}\right)$$
   con $T_{1/2} = 45\text{ min}$ para eventos efímeros comunitarios, $30\text{ min}$ si un feed SRTI queda obsoleto y $365\text{ días}$ para señales estáticas.
3. **Confirmaciones / refutaciones netas ($F_{\text{conf}}$):**
   $$F_{\text{conf}} = \frac{P + \alpha}{P + N + \alpha + \beta}, \quad \alpha = 1.0,\ \beta = 0.6$$
4. **Coherencia cartográfica ($F_{\text{map}}$):** `1.0` si distancia perpendicular $d_{\perp} \le 12\text{ m}$; decae linealmente hasta `0.2` en $d_{\perp} \ge 40\text{ m}$; limitado a $\le 0.30$ si la clase de vía es incoherente.
5. **Coherencia de dirección ($F_{\text{dir}}$):** `1.0` si es bidireccional o $\Delta\theta \le 25^\circ$; decae linealmente entre $25^\circ$ y $60^\circ$; **`0.0` estricto si $\Delta\theta > 60^\circ$**.
6. **Vigencia temporal ($F_{\text{valid}}$):** `1.0` si está activo y dentro de `[valid_from, valid_to]`; `0.5` si horario/ordenanza no verificada; **`0.0` si inactivo, archivado o caducado**.
7. **Historial de errores ($F_{\text{hist}}$):**
   $$F_{\text{hist}} = 1.0 - \min\left(0.80,\ 0.80 \cdot \frac{E_{\text{err}} + 0.5}{E_{\text{total}} + 5.0}\right)$$

### 3.2 Compuerta de veto ($V_{\text{gate}}$), pesos convexos y umbrales

$$V_{\text{gate}} = \mathbb{I}(F_{\text{valid}} > 0) \cdot \mathbb{I}(F_{\text{dir}} > 0) \cdot \mathbb{I}(\text{status} \neq \text{REJECTED})$$

$$C = V_{\text{gate}} \cdot \Big( 0.28\,F_{\text{source}} + 0.16\,F_{\text{age}} + 0.16\,F_{\text{conf}} + 0.12\,F_{\text{map}} + 0.12\,F_{\text{dir}} + 0.08\,F_{\text{valid}} + 0.08\,F_{\text{hist}} \Big)$$

| Rango de $C$ / Condición | Estado (`VerificationStatus`) | Efecto en mapa y alertas |
| :--- | :--- | :--- |
| $C \ge 0.800$ | `VERIFIED` | Publicación plena y elegibilidad en rutas. |
| $0.550 \le C < 0.800$ | `PENDING` | Aviso etiquetado como pendiente de confirmación. |
| $0.300 \le C < 0.550$ | `DISPUTED` | Referencia oculta en conducción normal para evitar fatiga. |
| $C < 0.300$ o $V_{\text{gate}} = 0$ | `EXPIRED` / `REJECTED` | Retirado automáticamente de alertas y rutas activas. |

---

## 4. Caducidad, anti-abuso, reputación por calidad y reglas anti-invención

- **Caducidad automática (`expire_stale_incidents`):** Expira incidencias cuando `valid_to < now`, `confidence_score < 0.300` o un reporte comunitario supera su TTL (`3 h` por defecto) sin confirmaciones.
- **Anti-duplicados, anti-spam y plausibilidad cinemática (`detect_spam_or_duplicate`):**
  - Rechaza teletransportes imposibles (`KINEMATIC_ANOMALY` si la velocidad implícita entre reportes del mismo usuario supera `220 km/h`).
  - Limita ráfagas (`RATE_SPAM_BURST` con máximo `3` reportes en `10 min` y *cooldown* de `15 min` en `120 m` para la misma categoría).
  - Fusiona reportes duplicados de otros usuarios dentro de `120 m` y $\Delta\theta \le 45^\circ$ (`DUPLICATE_MERGED`) en lugar de duplicar pines.
- **Reputación comunitaria por calidad y consistencia (`update_user_reputation`):**
  - Nunca premia el volumen bruto: los reportes duplicados o en ráfaga (`is_duplicate_or_spam=True`) aportan **ganancia `0`** incluso si el evento era real.
  - Solo las aportaciones verificadas y consistentes elevan la reputación (tope `0.98`), mientras los falsos positivos aplican una penalización asimétrica mayor.
- **Reglas obligatorias de veracidad (`RV-01` a `RV-06`):**
  - **`RV-01`:** Prohibido inventar límites de velocidad ausentes (`SpeedLimitKind.UNKNOWN`, `maxspeed_kmh = null`).
  - **`RV-02`:** Prohibido inventar plazas libres de parking, carga eléctrica o precios de combustible sin fuente en vivo.
  - **`RV-03`:** Todo dato expone fuente, fecha de actualización, estado de verificación y `confidence_score`.
  - **`RV-04`:** Los datos predictivos (`INFERRED`) y pendientes (`PENDING`) nunca comparten iconografía ni redacción con hechos oficiales confirmados.
  - **`RV-05`:** Ante conflicto entre mapa base y señalización temporal (`SRTI` o `ROAD AI`), prevalece la alerta de precaución recordando la señal física.
  - **`RV-06`:** Separación taxonómica estricta entre `RADAR`, `CAMERA` y `CONTROL`.
