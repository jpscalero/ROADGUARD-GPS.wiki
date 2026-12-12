# Arquitectura y Módulos — ROADGUARD GPS

Navegación Wiki: [Inicio](Home) · **Arquitectura y Módulos** · [Fuentes de Datos y Sistema de Confianza](05-Fuentes-de-Datos-y-Sistema-de-Confianza) · [Modelo de Datos y Referencia API](06-Modelo-de-Datos-y-Referencia-API)

---

## 1. Visión arquitectónica y principios de diseño

**ROADGUARD GPS** adopta una arquitectura **híbrida *offline-first* en cliente nativo** y **orientada a eventos geoespaciales en servidor**, diseñada para España (`es-ES`, con localización base en `ca`, `eu`, `gl` y `en`) bajo cinco invariantes no negociables:

1. **Primacía absoluta de la señal física:** Ninguna alerta digital, inferencia predictiva (`ROADGUARD PREDICT`) ni detección por cámara (`ROAD AI`) sustituye a la señalización física de la vía ni a las indicaciones de los agentes (art. 133 RGC).
2. **Prohibición de invención (`RV-01` / `RV-02`):** Los tramos sin límite verificado se exponen como `UNKNOWN` (`maxspeed_kmh = null`); las plazas libres de aparcamiento y precios de carburante sin feed en vivo permanecen en `null`.
3. **Diferenciación estricta `RADAR` / `CAMERA` / `CONTROL`:** Las cámaras CCTV o de cinturón/móvil nunca se clasifican como cinemómetros ni heredan `speed_limit_kmh`.
4. **Cumplimiento legal España y transfronterizo (`ES`/`FR`/`DE`/`CH`):** Avisador GPS legal (art. 13.6 LTSV), bloqueo estricto de reportes comunitarios de controles policiales, alcohol o drogas (`LO 4/2015` art. 36.23), OBD-II estrictamente solo-lectura y adaptación fronteriza automática.
5. **Seguridad vial sin muros de pago ni publicidad invasiva:** Todas las alertas esenciales de seguridad vial permanecen en el nivel gratuito `FREE`.

---

## 2. Stack tecnológico justificado

| Capa / Plataforma | Tecnología verificada en el repositorio | Justificación técnica frente a alternativas |
| :--- | :--- | :--- |
| **Android Nativo (Fases 1–5)** | **Kotlin `2.2.10`** · **Jetpack Compose** (BOM `2025.02.00`, Material 3) · AGP `8.7.3` · Gradle `8.11.1` · JDK `17` (`compileSdk 35`, `targetSdk 35`, `minSdk 24`) · Coroutines `1.9.0` · DataStore `1.1.2` · OkHttp `4.12.0` · JUnit `5.11.4` | Frente a *Flutter* o *React Native*, evita puentes Dart/JS en la ruta crítica: acceso directo a `ForegroundService` GNSS en segundo plano, audio vehicular Bluetooth A2DP/HFP-SCO, `CarAppService` (`androidx.car.app:app:1.7.0` + `app-projected:1.7.0`) para **Android Auto**, y renderizado directo sin *PlatformView*. |
| **Cartografía Móvil** | **MapLibre Native Android SDK `13.8.0`** (`org.maplibre.gl:android-sdk:13.8.0`) y MapLibre Native iOS | Renderizado vectorial nativo con backend Vulkan por defecto desde v13.0.0, uso directo de teselas abiertas OSM sin *vendor lock-in* ni restricciones de caché de SDKs comerciales propietarios. |
| **Visión en Dispositivo (`ROAD AI`, Fase 5)** | **CameraX `1.4.1`** (`camera-core`, `camera-camera2`, `camera-lifecycle`) + **Google LiteRT `1.0.1`** (`com.google.ai.edge.litert:litert:1.0.1`) | Análisis de fotogramas *zero-copy* en memoria volátil sin grabar ni subir vídeo al servidor, gobernado por `ThermalGovernor` y `FrameDeduplicator`. *(No se incluyen pesos `.tflite` entrenados en el repositorio.)* |
| **Apple iOS + CarPlay (Fase 6)** | **Swift `5.9`** (`Package.swift`, iOS `16+` / macOS `13+`) · **SwiftUI** · `CoreLocation` · `AVSpeechSynthesizer` · `CarPlay` (`CPMapTemplate`) · `Localizable.xcstrings` | Paridad nativa en el núcleo puro (`RoadGuardCore`) y soporte directo del *framework* CarPlay (`CarPlaySceneDelegate`) con localización en 5 idiomas (`es`, `en`, `ca`, `eu`, `gl`). |
| **Backend Modular** | **Python `3.12`** (`http.server.ThreadingHTTPServer` + `sqlite3` sin dependencias obligatorias externas) + **PostgreSQL `16` / PostGIS `3.4`** (`postgis/postgis:16-3.4`) + **Redis `7`** (`redis:7-alpine`) | Permite ejecutar y probar toda la API localmente solo con biblioteca estándar, manteniendo esquema productivo PostGIS con índices `GIST`, ingesta XML/CAP/Overpass y despliegue Docker Compose reproducible. |
| **Motores de Rutas** | **`RoadGraphRouter` (A* / Dijkstra)** + **`ValhallaAdapter`** (`ROADGUARD_VALHALLA_URL`) + **OSRM público** opcional (`--real-data`) | `RoadGraphRouter` evalúa en tiempo real restricciones físicas (`height_m`, `width_m`, `weight_t`), distintivos ZBE, peajes, autopistas, ferris, carriles y estimación energética (`is_estimated=True`). En servidor productivo escala con Valhalla (y opcionalmente OSRM público en modo `--real-data`). |

---

## 3. Diagrama de arquitectura del sistema

```mermaid
flowchart TD
    subgraph CLIENTS["Clientes Nativos y Prototipo"]
        AND["Android App (Kotlin 2.2.10 + Compose + MapLibre 13.8.0 + Android Auto)"]
        RAI["Android ROAD AI (CameraX 1.4.1 + LiteRT 1.0.1)"]
        IOS["iOS App (Swift 5.9 + SwiftUI + CarPlay)"]
        PRO["Prototipo Web Offline (HTML/CSS/JS)"]
    end

    subgraph BACKEND["Backend Modular Python 3.12 (roadguard_api)"]
        SRV["server.py (REST + SSE ThreadingHTTPServer)"]
        AUTH["auth.py (PBKDF2 + JWT HS256 + Refresh Rotation)"]
        RT["realtime.py (PubSub + SSE bbox)"]
        TRUST["trust_engine.py (7 Factores + V_gate + Anti-Abuso)"]
        SPAT["spatial.py (Corredores, Paralelas, Margen 0/3/5/10/15)"]
        RTR["routing_engine.py (A*/Dijkstra + ValhallaAdapter)"]
        PRED["predict_engine.py (Curvatura Menger + Pendiente)"]
        ING["ingestor.py + datex2_parser.py (DATEX II, AEMET CAP, OSM)"]
        ONL["online_sources.py (Nominatim, OSRM, Overpass, Feed Radares)"]
        OFF["offline_manager.py (Paquetes gzip + SHA-256)"]
        FEAT["road_intelligence.py + stats_engine.py + services_poi.py + road_ai_fusion.py + obd2_parser.py + subscriptions.py"]
        STR["storage.py (SQLite + RGPD + Geo-Compliance)"]
    end

    subgraph DATA["Almacenamiento e Infraestructura"]
        SQLITE["SQLite Local / :memory:"]
        PG["PostgreSQL 16 + PostGIS 3.4 (schema_postgis.sql)"]
        REDIS["Redis 7 (docker-compose.yml)"]
    end

    AND -->|"HTTPS REST + SSE"| SRV
    RAI -->|"Fusión local 5 fuentes"| AND
    IOS -->|"HTTPS REST + SSE"| SRV
    PRO -.->|"Referencia visual offline"| SRV

    SRV --> AUTH
    SRV --> RT
    SRV --> STR
    STR --> TRUST
    STR --> SPAT
    STR --> RTR
    STR --> PRED
    STR --> ING
    STR --> ONL
    STR --> OFF
    STR --> FEAT

    STR --> SQLITE
    PG -.->|"Esquema producción GIST"| STR
    REDIS -.->|"Caché y PubSub producción"| RT
```

---

## 4. Inventario completo de módulos y enlaces al código fuente

### 4.1 Módulos Android (`android/`)

| Módulo / Archivo | Propósito verificado | Código fuente en GitHub |
| :--- | :--- | :--- |
| **Configuración Gradle** | Catálogo de versiones (`libs.versions.toml`) y módulos `:app`, `:core-navigation`, `:road-ai`, `:watchdog`. | [settings.gradle.kts](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/settings.gradle.kts) · [libs.versions.toml](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/gradle/libs.versions.toml) |
| **`:core-navigation` (Modelos y Geodesia)** | Modelos de señales/radares/vehículos/suscripciones, geodesia `SpatialMath`, `SpeedLimitEvaluator` y `AlertFilterEngine`. | [RoadModels.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/RoadModels.kt) · [SpatialMath.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/SpatialMath.kt) · [SpeedLimitEvaluator.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/SpeedLimitEvaluator.kt) · [AlertFilterEngine.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/AlertFilterEngine.kt) |
| **`:core-navigation` (Rutas, Predict y OBD-II)** | Seguimiento turn-by-turn, motor predictivo Menger, vehículos/ZBE, planes y parser OBD-II solo lectura. | [TurnByTurnTracker.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/TurnByTurnTracker.kt) · [RoadGuardPredictEngine.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/RoadGuardPredictEngine.kt) · [VehicleProfileModels.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/VehicleProfileModels.kt) · [SubscriptionModels.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/SubscriptionModels.kt) · [Obd2ReadOnlyParser.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/Obd2ReadOnlyParser.kt) |
| **`:road-ai` (Visión Fase 5)** | CameraX `1.4.1` + LiteRT `1.0.1` en memoria volátil, deduplicación multi-frame, fusión y gobernador térmico. | [build.gradle.kts](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/build.gradle.kts) · [RoadAiCameraAnalyzer.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/kotlin/com/roadguard/roadai/RoadAiCameraAnalyzer.kt) · [TrafficSignClassifier.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/kotlin/com/roadguard/roadai/TrafficSignClassifier.kt) · [RoadAiFusionEngine.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/kotlin/com/roadguard/roadai/RoadAiFusionEngine.kt) · [ThermalGovernor.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/road-ai/src/main/kotlin/com/roadguard/roadai/ThermalGovernor.kt) |
| **`:app` (Navegación, MapLibre, Auto, OBD-II)** | Compose UI, `RoadGuardMapView`, `RoadGuardLocationService`, `VoiceAlertEngine`, `RoadGuardCarAppService`, repositorios DataStore/API y `NavigationViewModel`. | [MainActivity.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/app/src/main/java/com/roadguard/gps/MainActivity.kt) · [NavigationViewModel.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/app/src/main/java/com/roadguard/gps/navigation/NavigationViewModel.kt) · [RoadGuardCarAppService.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/app/src/main/java/com/roadguard/gps/car/RoadGuardCarAppService.kt) · [RoadGuardMapView.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/app/src/main/java/com/roadguard/gps/ui/components/RoadGuardMapView.kt) · [RoadGuardApiClient.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/app/src/main/java/com/roadguard/gps/data/RoadGuardApiClient.kt) |
| **`:watchdog`** | Módulo auxiliar Android de supervisión incluido en el workspace Gradle (`com.roadguard.watchdog`). | [build.gradle.kts](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/watchdog/build.gradle.kts) · [WatchdogEngine.kt](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/watchdog/src/main/java/com/roadguard/watchdog/core/WatchdogEngine.kt) |

### 4.2 Módulos Backend (`backend/`)

| Módulo / Archivo | Responsabilidad verificada | Código fuente en GitHub |
| :--- | :--- | :--- |
| **Núcleo y Modelos** | Enums de fuentes/verificación/categorías `RADAR`/`CAMERA`/`CONTROL` y geodesia/velocidad. | [models.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/models.py) · [spatial.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/spatial.py) |
| **Confianza e Ingesta** | Trust Engine (7 factores + veto), parsers DATEX II v3.7, AEMET CAP v1.2, OSM Overpass y conectores `--real-data`. | [trust_engine.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/trust_engine.py) · [datex2_parser.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/datex2_parser.py) · [ingestor.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/ingestor.py) · [online_sources.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/online_sources.py) |
| **Routing, Predict e Inteligencia** | A*/Dijkstra con gálibo/ZBE + ValhallaAdapter, curvatura de Menger/pendiente y análisis previo de corredor. | [routing_engine.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/routing_engine.py) · [predict_engine.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/predict_engine.py) · [road_intelligence.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/road_intelligence.py) |
| **Seguridad, Tiempo Real y Offline** | PBKDF2-HMAC-SHA256 + JWT HS256 + refresh rotation, broker SSE por `bbox` y paquetes `gzip` + `SHA-256`. | [auth.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/auth.py) · [realtime.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/realtime.py) · [offline_manager.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/offline_manager.py) |
| **Stats, POIs, AI, OBD y Planes** | Road Stats, POIs anti-invención, fusión ROAD AI (5 fuentes), OBD-II solo lectura y suscripciones sin muro de seguridad. | [stats_engine.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/stats_engine.py) · [services_poi.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/services_poi.py) · [road_ai_fusion.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/road_ai_fusion.py) · [obd2_parser.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/obd2_parser.py) · [subscriptions.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/subscriptions.py) |
| **Persistencia, Servidor y Esquema** | SQLite + RGPD + geo-compliance, servidor REST/SSE `ThreadingHTTPServer`, DDL PostGIS y Dockerfile. | [storage.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/storage.py) · [server.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/roadguard_api/server.py) · [schema_postgis.sql](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/sql/schema_postgis.sql) · [Dockerfile](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/backend/Dockerfile) |

### 4.3 Módulos iOS (`ios/`), Prototipo (`prototype/`), Pruebas (`tests/`) y Documentación (`docs/`)

| Área | Contenido principal | Enlaces directos en GitHub |
| :--- | :--- | :--- |
| **`ios/` (Fase 6)** | Paquete Swift `RoadGuardCore` (paridad de lógica y tests XCTest), app SwiftUI, MapLibre iOS, CarPlay y localización `Localizable.xcstrings`. | [Package.swift](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Package.swift) · [SpatialMath.swift](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/SpatialMath.swift) · [CarPlaySceneDelegate.swift](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/CarPlaySceneDelegate.swift) · [Localizable.xcstrings](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/Resources/Localizable.xcstrings) |
| **`prototype/`** | Prototipo web interactivo 100 % offline con 18 vistas/flujos, simulador de ruta y validación OBD-II/Car. | [index.html](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/prototype/index.html) · [styles.css](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/prototype/styles.css) · [app.js](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/prototype/app.js) |
| **`tests/`** | Suites Python (`unittest`) y Node (`node --test`) de API, DATEX II/Trust, corredores sintéticos, prototipo e invariantes legales/seguridad. | [test_backend_api.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/tests/test_backend_api.py) · [test_datex2_and_trust.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/tests/test_datex2_and_trust.py) · [test_spatial_corridors.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/tests/test_spatial_corridors.py) · [test_phases_2_to_6_backend.py](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/tests/test_phases_2_to_6_backend.py) · [test_prototype_and_contracts.mjs](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/tests/test_prototype_and_contracts.mjs) · [test_full_roadmap_structure.mjs](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/tests/test_full_roadmap_structure.mjs) |
| **`docs/`** | Entregables 1–16, contrato OpenAPI `3.1.0` y guía Quickstart verificada. | [INDEX.md](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/INDEX.md) · [openapi.yaml](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/api/openapi.yaml) · [API_QUICKSTART.md](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/API_QUICKSTART.md) |
