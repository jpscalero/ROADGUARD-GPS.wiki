# ROADGUARD PREDICT y ROAD AI (Fases 2 y 5)

Navegación en la Wiki: [Inicio](Home) · [iOS, Apple CarPlay y Localización](08-iOS-Apple-CarPlay-y-Localizacion)

Esta página documenta los dos motores avanzados de anticipación preventiva y asistencia visual de **ROADGUARD GPS**:

1. **`ROADGUARD PREDICT`:** anticipación geométrica y contextual disponible en Android ([`RoadGuardPredictEngine.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/RoadGuardPredictEngine.kt)), iOS ([`RoadGuardPredictEngine.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/RoadGuardPredictEngine.swift)) y Backend Python ([`predict_engine.py`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/predict_engine.py)).
2. **`ROAD AI` (`android/road-ai/`):** módulo de visión local en dispositivo basado en **CameraX** y **Google LiteRT** (`org.tensorflow.lite.Interpreter`), ejecutado 100 % en memoria volátil y protegido por gobernador térmico, deduplicación multi-frame y separación estricta de 5 orígenes de datos.

> [!IMPORTANT]
> **Reglas transversales de veracidad e integridad:**
> - **Prevalencia de la señalización física (art. 18 RGC):** ni `ROADGUARD PREDICT` ni `ROAD AI` sustituyen las señales de tráfico o indicaciones de los agentes, ni toman el control del vehículo (`isAdvisoryOnly = true`, `takesVehicleControl = false`).
> - **Política anti-invención (`RV-01`):** ningún motor inventa límites de velocidad reglamentarios ante `UNKNOWN`, pendientes sin datos reales de altitud, ni radares confirmados desde inferencias geométricas.
> - **Transparencia sobre pesos `.tflite`:** el repositorio **NO incluye pesos binarios entrenados (`.tflite`)**; se distribuye el pipeline completo de preprocesamiento, cargador externo para modelos compatibles y un arnés de pruebas con puntuaciones sintéticas (`SyntheticScoreInferenceBackend`).

---

## 1. `ROADGUARD PREDICT` — Anticipación Geométrica y Contextual

`ROADGUARD PREDICT` analiza la geometría futura de la ruta, atributos cartográficos reales, incidencias activas e información meteorológica oficial (AEMET) para advertir con antelación de riesgos de conducción.

### 1.1 Implementación Multi-Plataforma

| Componente | Archivo fuente | Enfoque y contrato de salida |
| :--- | :--- | :--- |
| **Android (`:core-navigation`)** | [`RoadGuardPredictEngine.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/RoadGuardPredictEngine.kt) · [`RoadPredictModels.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/RoadPredictModels.kt) | `evaluateCorridor(...)` devuelve `List<PredictEvent>` ordenados por distancia hacia delante (`lookaheadMeters = 1200.0 m`) con deduplicación en ventana de `110.0 m`. |
| **iOS (`RoadGuardCore`)** | [`RoadGuardPredictEngine.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/RoadGuardPredictEngine.swift) · [`SpatialMath.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/SpatialMath.swift) | `assessUpcomingCorridor(...)` genera `RoadPredictAssessment` (`LOW`/`MODERATE`/`HIGH`) y `buildInferredRoadElement(...)` construye un `RoadElement` `INFERRED` cuando el riesgo supera `.LOW`. |
| **Backend (`roadguard_api`)** | [`predict_engine.py`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/predict_engine.py) · `POST /v1/predict/corridor` | `analyze_corridor_predictions(...)` procesa puntos de ruta, aristas del grafo (`edges`), señales (`signs`), incidencias (`incidents`), clima y perfil de vehículo (`CAR`/`VAN`/`TRUCK`/`CAMPER`). |

### 1.2 Curvatura de Menger $\kappa$ sobre 3 Puntos

En las tres plataformas, la geometría de giro se estima proyectando tres vértices consecutivos $(P_1, P_2, P_3)$ sobre el plano tangente local en $P_2$ (`111 320 m/°` en latitud y factor $\cos(\text{lat}_2)$ en longitud) para calcular el radio del círculo circunscrito:

$$\kappa = \frac{4\Delta}{a \cdot b \cdot c} = \frac{2 \cdot \left|(x_2 - x_1)(y_3 - y_1) - (y_2 - y_1)(x_3 - x_1)\right|}{a \cdot b \cdot c}, \qquad R = \frac{1}{\kappa}$$

- **Tramos rectos o degenerados:**
  - Android exige segmentos `>= 5.0 m` (`MIN_CURVE_SEGMENT_METERS`) y `doubleArea > 1e-6`; de lo contrario devuelve `Double.POSITIVE_INFINITY`.
  - Backend exige `a, b, c >= 1.0 m`, `twice_area > 1e-3` y `radius <= 100 000.0 m`; si no, devuelve `None`.
  - iOS (`SpatialMath.mengerRadiusMeters`) exige `a * b * c > 1e-6` y `curvature > 1e-6`; si no, devuelve `nil`.
- **Umbrales de curva cerrada:**
  - **Android:** `SHARP_CURVE_RADIUS_METERS = 180.0 m` y `VERY_SHARP_CURVE_RADIUS_METERS = 85.0 m` (eleva a `HIGH_ATTENTION` si `currentSpeedKmh >= 50`).
  - **Backend:** `45.0 m` en tramos urbanos (`is_urban = True`) y `140.0 m` en carretera, calculando velocidad orientativa $v = \sqrt{\mu_{\text{lat}} \cdot g \cdot R}$ ($g = 9.81\text{ m/s}^2$, redondeada en `[20, 120]` km/h y ajustada por masa/tipo de vehículo: `× 0.72` en `TRUCK`/`CAMPER`, `× 0.85` en `VAN`).
  - **iOS:** calcula velocidad de confort para $R < 350.0\text{ m}$ (redondeo a múltiplos de `5 km/h` en `[20, 120]`) y pondera el riesgo de curva (`0.92` si $R \le 60$, `0.72` si $R \le 120$, `0.45` si $R \le 220$, `0.10` en otro caso) dentro de la puntuación compuesta `0.42·curveRisk + 0.23·history + 0.20·weather + 0.15·invive + speedPenalty`.

### 1.3 Pendiente `%`, Transiciones de Límite e Infraestructura Real

- **Pendiente porcentual únicamente con altitud real:**
  - Android (`computeSlopePercent`) y Backend (`compute_slope_percent`) devuelven `null`/`None` si falta la altitud en cualquiera de los extremos (`altitudeMeters` / `elevation_m`).
  - Android requiere una distancia horizontal mínima `>= 10.0 m` y acota pendientes plausibles al intervalo `[6.0 %, 25.0 %]` (`MIN_STEEP_GRADE_PERCENT..MAX_PLAUSIBLE_GRADE_PERCENT`), elevando a `CAUTION` en descensos `<= -7.5 %`.
  - Backend emite `STEEP_GRADIENT` cuando `|slope| >= 6.0 %` (o desde el atributo `slope_pct` del grafo), marcando severidad `HIGH` a partir de `10.0 %` (o `>= 7.0 %` en vehículos pesados).
- **Cambios bruscos de límite:**
  - Tanto Android (`SPEED_TRANSITION`) como Backend (`SPEED_LIMIT_DROP`) detectan caídas de límite `>= 20 km/h` entre segmentos consecutivos o frente a la velocidad actual. Android ignora explícitamente segmentos con `SpeedLimitKind.UNKNOWN`.
- **Atributos reales de vía e incidencias:**
  - **Android (`RoadSegmentHint`):** `TUNNEL_AHEAD` (posible pérdida GNSS), `BRIDGE_AHEAD`, `ROADWORKS_ZONE` y `URBAN_ENTRY`.
  - **Backend (`edges`, `incidents`, `signs`):** `TUNNEL_AHEAD`, `BRIDGE_EXPOSED`, `ROAD_NARROWING` (estrechamientos o vía secundaria de 1 carril), `ROUNDABOUT_AHEAD`, `URBAN_TRANSITION`, `TEMPORARY_WORKZONE` (`ES:P-18` / `TEMPORARY`) y `CONTEXT_ROADWORK` / `CONTEXT_ACCIDENT` / `CONTEXT_ROAD_CLOSURE`.

### 1.4 Contexto Meteorológico AEMET y Política Anti-Invención

1. **Ingesta AEMET CAP v1.2 en Backend ([`datex2_parser.py`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/datex2_parser.py) · `POST /v1/ingest/aemet`):** `parse_aemet_cap_xml` extrae centroides CAP, niveles de aviso (`aemet_level`, `cap_severity`) e incidencias `WEATHER_AEMET`, incorporadas en `analyze_corridor_predictions` como `CONTEXT_WEATHER_AEMET`.
2. **Degradación de adherencia lateral en curva:**
   - **Backend:** ajusta $\mu_{\text{lat}}$ desde `0.28` (seco) a `0.19` (`RAIN`/`WET`/`LLUVIA`), `0.22` (`FOG`/`NIEBLA`) y `0.11` (`SNOW`/`ICE`/`NIEVE`/`HIELO`), y eleva a `MEDIUM` el riesgo de `BRIDGE_EXPOSED` bajo `WIND`/`ICE`/`SNOW`.
   - **iOS:** reduce $\mu$ de `0.28` a `0.16` cuando `weatherRiskFactor >= 0.35`, priorizando `PredictHazardKind.ADVERSE_WEATHER` si `weatherRiskFactor >= 0.50`.
3. **Política anti-invención estricta:**
   - En los tres motores, toda inferencia geométrica o estadística se etiqueta obligatoriamente como `SourceKind.INFERRED` / `VerificationState.INFERRED` (en iOS, además, `isInferredOnly = true`, `claimsConfirmedRadar = false`, `speedLimitKind = .UNKNOWN`, `speedLimitKmh = nil`, `enforcementCategory = nil`).
   - Cuando faltan datos geométricos (`< 3` puntos), altitudes (`elevation_m == None`) o límites (`UNKNOWN`), el motor no fabrica alertas sintéticas.

---

## 2. `ROAD AI` — Asistencia Visual Local en Dispositivo (`android/road-ai/`)

El módulo [`android/road-ai/`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/build.gradle.kts) (`com.roadguard.roadai`, `compileSdk = 35`, `minSdk = 24`, Java 17) se enlaza con `:core-navigation`, **CameraX `1.4.1`** (`camera-core`, `camera-camera2`, `camera-lifecycle`) y **Google LiteRT `1.0.1`** (`com.google.ai.edge.litert:litert`).

```mermaid
flowchart LR
    CAM["CameraX ImageAnalysis.Analyzer\n(YUV_420_888 / RGBA_8888)"] -->|"Opt-in + ThermalGovernor"| RAM["RgbFrameBuffer en RAM volatil\n+ imageProxy.close() en finally"]
    RAM -->|"ROI [0.10, 0.05, 0.90, 0.78]\nResize bilineal 224x224"| CLS["TrafficSignClassifier\n(Float32 NHWC · Umbral >= 0.72f)"]
    CLS -->|"Estado inicial UNVERIFIED"| DED["FrameDeduplicator\n(>= 3 frames <= 1500 ms · <= 35 m)"]
    DED -->|"Promocion a VISUAL_RECOGNIZED\nSupresion 20 s / 52.5 m"| FUS["RoadAiFusionEngine\n(5 clasificaciones + AEMET + Mapa)"]
```

### 2.1 `RoadAiCameraAnalyzer` — Privacidad y Memoria Volátil

Implementado en [`RoadAiCameraAnalyzer.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/kotlin/com/roadguard/roadai/RoadAiCameraAnalyzer.kt):

- **Cero grabación continua de vídeo:** implementa únicamente `ImageAnalysis.Analyzer` sin `VideoCapture`, `MediaRecorder` ni escritura en disco (`isContinuousVideoRecordingEnabled = false`).
- **Cero envío automático de imágenes:** `isAutomaticImageUploadAllowed = false`. Ningún fotograma abandona el terminal.
- **Sin permiso `CAMERA` por defecto:** [`AndroidManifest.xml`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/AndroidManifest.xml) omite `android.permission.CAMERA`; la app anfitriona lo solicita solo si el conductor activa `ROAD AI` (`isUserOptedIn = true`).
- **Cierre garantizado en `finally`:** cada `ImageProxy` se convierte en RAM a `RgbFrameBuffer` (`extractVolatileRgbFrame`) y se libera de inmediato en `finally { imageProxy.close() }`.
- **Telemetría reactiva:** expone `telemetryFlow: StateFlow<RoadAiTelemetry>` (incluyendo `zeroContinuousRecordingVerified` y `zeroImageUploadVerified`) y `fusionResultFlow: StateFlow<RoadAiFusionResult?>`.

### 2.2 `TrafficSignClassifier` — ROI, Tensor `Float32`, Catálogo DGT y Pesos Externos

Implementado en [`TrafficSignClassifier.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/kotlin/com/roadguard/roadai/TrafficSignClassifier.kt) y [`RoadAiModels.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/kotlin/com/roadguard/roadai/RoadAiModels.kt):

1. **Recorte y normalización reales (`preprocessToFloat32Rgb`):**
   - Recorta la región frontal `DEFAULT_ROAD_ROI = CropRegion(0.10f, 0.05f, 0.90f, 0.78f)`.
   - Re-muestrea mediante interpolación bilineal a **`224 × 224 × 3`** (`DEFAULT_INPUT_WIDTH × DEFAULT_INPUT_HEIGHT × RGB_CHANNELS`).
   - Normaliza a `Float32` en disposición NHWC (`150 528` floats) con modo `ZERO_TO_ONE` (`[0, 1]`, defecto) o `MINUS_ONE_TO_ONE` (`[-1, 1]`), convertible a `ByteBuffer` nativo directo (`toDirectByteBuffer()`).
2. **Umbral estricto y catálogo DGT (`DGT_LABEL_MAP`, 18 clases):**
   - Rechaza de forma estricta cualquier puntuación `< 0.72f` (`MIN_CONFIDENCE_THRESHOLD`) registrando `rejectedLowConfidenceCount`.
   - Clases soportadas (`RoadObjectClass`):
     - Prioridad: `ES:R-2` (STOP), `ES:R-1` (Ceda el paso).
     - Velocidad `R-301`: `ES:R-301-30`, `40`, `50`, `60`, `70`, `80`, `90`, `100`, `110`, `120`.
     - Peligro / intersección: `ES:P-18` (Obras), `ES:P-20` (Paso de peatones), `ES:P-3` (Semáforo).
     - Usuarios vulnerables y obstáculos: `OBS:PEDESTRIAN`, `OBS:CYCLIST`, `OBS:STOPPED_VEHICLE`.
   - Toda detección aceptada comienza marcada como `AiSourceClassification.UNVERIFIED` (`consecutiveFrames = 1`).
3. **Transparencia sobre pesos `.tflite` externos:**
   - El módulo declara la constante `NO_BUNDLED_WEIGHTS_NOTICE = "NO_TRAINED_WEIGHTS_BUNDLED: El repositorio no incluye pesos .tflite binarios entrenados."`.
   - En ausencia de modelo externo, `UnloadedModelBackend` devuelve `InferenceStatus.NO_WEIGHTS_LOADED` sin simular detecciones.
   - En producción, el integrador carga un modelo `.tflite` externo con `loadModelFromFile(File, numThreads)` o `loadModelFromAssets(AssetManager, assetPath, numThreads)` sobre `LiteRtInterpreterBackend` (`org.tensorflow.lite.Interpreter`, `1..4` hilos).
   - En pruebas JUnit 5, `SyntheticScoreInferenceBackend` suministra vectores sintéticos deterministas para validar preprocesamiento, catálogo `ES:*` y corte en `0.72f`.

### 2.3 `ThermalGovernor` — Protección Térmica del GPS y Batería

Implementado en [`ThermalGovernor.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/kotlin/com/roadguard/roadai/ThermalGovernor.kt) (mitigación **`RT-06`**) leyendo `BatteryManager` (`ACTION_BATTERY_CHANGED`) y `PowerManager.currentThermalStatus` (Android 10+):

| Condición (orden de evaluación) | `ThermalLevel` | Cadencia objetivo | Cámara (`isCameraAllowed`) | GPS (`isGpsProtected`) |
| :--- | :--- | :---: | :---: | :---: |
| Batería `< 15 %` (`MIN_BATTERY_UNCHARGED_PERCENT`) sin carga | `SUSPENDED` | `0.0 FPS` | Bloqueada (`false`) | `true` |
| Temperatura `>= 43.0 °C` o `THERMAL_STATUS_SEVERE` (`>= 3`) | `SUSPENDED` | `0.0 FPS` | Suspendida (`false`) | `true` |
| Temperatura `>= 38.0 °C` o `THERMAL_STATUS_MODERATE` (`>= 2`) | `THROTTLED` | `3.0 FPS` (~333 ms) | Degradada (`true`) | `true` |
| `< 38.0 °C` y batería/carga válidas | `NOMINAL` | `8.0 FPS` (125 ms) | Permitida (`true`) | `true` |

### 2.4 `FrameDeduplicator` — Confirmación Multi-Frame y Supresión

Implementado en [`FrameDeduplicator.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/kotlin/com/roadguard/roadai/FrameDeduplicator.kt):

- **Confirmación mínima (`>= 3` fotogramas):** exige `DEFAULT_REQUIRED_COHERENT_FRAMES = 3` detecciones del mismo `dgtCode` separadas por un máximo de `1 500 ms` (`DEFAULT_MAX_FRAME_GAP_MS`); una pausa superior reinicia la racha a `1`.
- **Coherencia espacial:** comprueba distancia `SpatialMath.haversineMeters <= 35.0 m` (`DEFAULT_SPATIAL_CLUSTER_RADIUS_METERS`) cuando existe posición estimada, y consistencia de caja (`IoU >= 0.20f` o desplazamiento de centro `<= 0.35f`).
- **Promoción y supresión:** al alcanzar 3 fotogramas coherentes, eleva la confianza (`max(latest, avg) + min((count - 1) * 0.02f, 0.06f)` hasta `0.99f`) y promueve a `AiSourceClassification.VISUAL_RECOGNIZED`. Detecciones repetidas dentro de **`20 000 ms`** y **`52,5 m`** (`35.0 * 1.5`) se suprimen (`suppressedDuplicatesCount`). Tracks inactivos caducan a los `30 000 ms`.

### 2.5 `RoadAiFusionEngine` y las 5 Categorías de Origen (Parte 5.2)

Implementado en [`RoadAiFusionEngine.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/kotlin/com/roadguard/roadai/RoadAiFusionEngine.kt) (y reflejado en el endpoint de backend `POST /v1/ai/fusion` vía [`road_ai_fusion.py`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/road_ai_fusion.py)):

| Categoría (`AiSourceClassification`) | Confirmada | Solo aviso | Mapeo `:core-navigation` | Criterio de asignación en fusión |
| :--- | :---: | :---: | :--- | :--- |
| `VISUAL_RECOGNIZED` | `true` | `true` | `VISUAL_AI` (`CONFIRMED`) | Detección local con `>= 3` frames y confianza `>= 0.72f`. |
| `MAP_REGISTERED` | `true` | `false` | `OFFICIAL` / `OPEN_MAP` | Datos cartográficos o feeds oficiales (`DGT`/`SCT`/`DT-GV`). |
| `COMMUNITY_REPORTED` | `false` | `true` | `COMMUNITY` | Aviso colaborativo de usuarios. |
| `INFERRED` | `false` | `true` | `INFERRED` | Estimación contextual de `ROADGUARD PREDICT`. |
| `UNVERIFIED` | `false` | `true` | `VISUAL_AI` (`PENDING`) | Detección preliminar (`< 3` frames) o elemento no comunitario pendiente. |

- **Discrepancia mapa vs visión (`visualMapDiscrepancyDetected`):** cuando una señal `VISUAL_RECOGNIZED` contradice `currentMapSpeedLimitKmh`, emite alerta de conflicto sin ocultar el mapa base y recordando la prevalencia de la señal física.
- **Meteorología adversa AEMET (`WeatherHazardContext`):** ante `RAIN`, `HEAVY_RAIN`, `FOG` o `SNOW_OR_ICE`, aplica `-0.08` a la confianza visual y añade `weatherVisibilityWarningEs`.
- **Verificación unitaria:** [`RoadAiEngineTest.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/test/java/com/roadguard/roadai/RoadAiEngineTest.kt) agrupa 12 pruebas JUnit 5 en 4 bloques (`ThermalGovernorTests`, `FrameDeduplicatorTests`, `TrafficSignClassifierTests`, `FusionAndOriginTests`), ejecutadas en CI mediante `./gradlew :road-ai:testDebugUnitTest`.
