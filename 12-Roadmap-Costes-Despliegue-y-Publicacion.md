# Roadmap, Costes, Despliegue y Publicación

> **Navegación Wiki:** [Inicio](Home) · [Privacidad, RGPD, Seguridad y Marco Legal](10-Privacidad-RGPD-Seguridad-y-Marco-Legal) · [Pruebas, Calidad y Métricas](11-Pruebas-Calidad-y-Metricas) · **Roadmap, Costes, Despliegue y Publicación**

Este documento sintetiza el plan de ejecución por fases (`docs/10_plan_desarrollo.md`), el modelo de monetización ética y costes (`docs/12_estimacion_costes.md`, `backend/roadguard_api/subscriptions.py`), la automatización CI/CD y despliegue (`docker-compose.yml`, `.github/workflows/roadguard-ci.yml`, `docs/16_estrategia_despliegue.md`), y las limitaciones reales pendientes antes de la distribución comercial.

---

## 1. Roadmap de Producto (Fases 1–6) y *Phase-Gates*

El desarrollo de **ROADGUARD GPS** abarca **62 semanas (~15 meses)** divididas en seis fases con compuertas de calidad (*Phase-Gates*) obligatorias:

| Fase | Nombre y duración | Entregables principales | Criterio de salida (*Phase-Gate*) |
| :--- | :--- | :--- | :--- |
| **Fase 1** | **MVP Legal España** (`12 semanas`) | Documentación + OpenAPI 3.1, Backend Python + PostGIS/SQLite, ingestor DGT NAP DATEX II v3.7 + OSM `ES:*`, *Trust Engine* 7 factores, `:core-navigation` Kotlin, Android Compose + MapLibre, TTS Bluetooth y prototipo offline. | 100 % corredores `SYNTH-01`..`SYNTH-10` (`Recall >= 99,5%`, `FP < 1,5%` en paralelas), latencia dispatch `< 250 ms`, Privacy Gate verde, ruta controlada $\ge 300\text{ km}$ con copiloto y estabilidad Android 14/15 (`<= 9%/h` mapa activo, `<= 4%/h` pantalla apagada). |
| **Fase 2** | **Navegación TBT y Enrutado Avanzado** (`10 semanas`) | Router A*/Valhalla multi-ruta (rápida, corta, eficiente, sin peajes), restricciones de vehículo pesado (gálibo/masa/ADR) y ZBE, `TurnByTurnTracker` y **Android Auto (`CarAppService` / `NavigationTemplate`)**. | 0 rutas generando paso por gálibo insuficiente o ZBE prohibida, recálculo `< 2,5 s`, validación DHU / coche real sin *crash* en Android Auto. |
| **Fase 3** | **`ROADGUARD PREDICT` y Meteorología** (`8 semanas`) | Curvatura de Menger, pendiente porcentual (solo con altitud real, sin inventar), anticipación de límites/curvas `INFERRED`, avisos meteorológicos **AEMET CAP v1.2** y comparativa de eficiencia orientativa. | Transparencia de etiquetas `INFERRED` y estimación orientativa, 0 falsos avisos en rectas y cobertura de pruebas de corredor. |
| **Fase 4** | **Visión Local `ROAD AI` y Estadísticas** (`8 semanas`) | Módulo `:road-ai` (`CameraX` buffer volátil RAM + `Google LiteRT` + gobernador térmico), fusión de 5 fuentes (`road_ai_fusion.py`) y estadísticas de viaje opt-in sin juicios punitivos (`stats_engine.py`). | 0 grabación continua de vídeo por defecto, pausado térmico automático a $\ge 43\text{ °C}$ sin bloqueo del HUD de navegación y precisión validada del modelo local. |
| **Fase 5** | **OBD-II Solo Lectura, POIs y Suscripciones Éticas** (`10 semanas`) | Parser ELM327 Modo 01 estrictamente solo lectura (`010D`/`010C`/`0105`/`012F`/`0142`), POIs de servicio con regla anti-invención `RV-02`, suscripciones `FREE`/`PREMIUM`/`PREMIUM_PLUS` y streaming SSE `/v1/stream/events`. | 100 % rechazo de comandos de escritura OBD-II (`04`/`ATSH`/UDS), 0 precios/plazas inventados sin fuente viva y seguridad vial esencial intacta en `FREE`. |
| **Fase 6** | **iOS + Apple CarPlay, Geo-Compliance UE y Hardening** (`14 semanas`) | Paquete Swift `RoadGuardCore`, app `RoadGuardApp` + `CarPlaySceneDelegate.swift`, motor geo-legal `ES/FR/DE/CH`, localización (`es`, `en`, `ca`, `eu`, `gl`), EIPD firmada y auditoría OWASP MASVS/ASVS. | `swift test` verde en `macos-latest`, *entitlement* CarPlay aprobado, verificación geo-legal en fronteras `FR`/`DE`/`CH` y auditoría de seguridad sin hallazgos críticos/altos abiertos. |

---

## 2. Modelo de Negocio Ético (`FREE` / `PREMIUM` / `PREMIUM_PLUS`)

ROADGUARD GPS prohíbe explícitamente cualquier modelo que cobre por seguridad vial esencial o inserte anuncios intrusivos en conducción (`invasive_ads_enabled = False`, `essential_safety_locked = False` en `backend/roadguard_api/subscriptions.py` y `EntitlementPolicy` en Kotlin):

| Plan | Precio orientativo (IVA 21 % incl.) | Ingreso neto est. (tras IVA + 15 % Apple/Google SBP) | Alcance funcional |
| :--- | :--- | :--- | :--- |
| **`FREE`** | **0,00 €** | `0,00 €` | **Seguridad vial esencial 100 % desbloqueada:** alertas de límites de velocidad, `STOP`, `Ceda el paso`, pasos de peatones, semáforos, radares fijos oficiales, incidencias SRTI críticas, peligros comunitarios, navegación núcleo y geovallado legal `ES/FR/DE/CH`. |
| **`PREMIUM`** | **2,99 €/mes**<br>o **24,99 €/año** | `~2,10 €/mes`<br>`~1,76 €/mes eq.` | Mapas regionales offline (`gzip` + `SHA-256`), perfiles pesados (gálibo/masa/ZBE), comparador multi-ruta avanzado, corredor AEMET completo, estadísticas exportables y Android Auto avanzado. |
| **`PREMIUM_PLUS`** | **5,99 €/mes**<br>o **49,99 €/año** | `~4,20 €/mes`<br>`~3,51 €/mes eq.` | Todo lo anterior + `ROADGUARD PREDICT` completo, `ROAD AI` en vivo (cuando el usuario lo active), telemetría pasiva OBD-II y vehículos ilimitados. |

### Implementación Real del Catálogo y Facturación Nativa en App

El modelo anterior está implementado de extremo a extremo (sin simulación de cobros en producción):
- **Backend (`backend/roadguard_api/subscriptions.py`, `server.py`):** catálogo `SUBSCRIPTION_PLANS_CATALOG`, endpoints `GET /v1/subscriptions/catalog`, `GET` / `PUT /v1/subscriptions`, `POST /v1/subscriptions/restore` y `GET /v1/subscriptions/check`, persistencia SQLite con migración `ALTER TABLE` (`billing_period`, `purchase_source`, `product_id`, `purchase_token_hash` solo como `SHA-256`) y límites de vehículo (`1` / `3` / ilimitado).
- **Android (`SubscriptionModels.kt`, `RoadGuardBillingManager.kt`, `NavigationViewModel.kt`, Compose UI):** integración oficial con **Google Play Billing `7.1.1`** (`com.android.billingclient:billing-ktx:7.1.1`) para SKUs `roadguard_premium_monthly`, `roadguard_premium_annual`, `roadguard_premium_plus_monthly` y `roadguard_premium_plus_annual`. En compilaciones `release` exige compra verificada en Play Store; la evaluación local sin coste queda estrictamente restringida a `BuildConfig.DEBUG`.
- **iOS (`SubscriptionModels.swift`, `StoreKitSubscriptionManager.swift`, `SubscriptionsView.swift`):** integración con **StoreKit 2** (`#if canImport(StoreKit)`) sobre los mismos SKUs y pantalla dedicada accesible desde `SettingsView`.
- **Bloqueos funcionales reales:** en `FREE`, las capacidades de pago (descarga de regiones offline, >1 vehículo o >3 en `PREMIUM`, comparador multi-ruta, `ROADGUARD PREDICT` y telemetría pasiva `OBD-II`) muestran tarjeta de actualización directa manteniendo desbloqueado el `100 %` de la seguridad vial esencial.

### Viabilidad Económica (Escenario 100.000 MAU con 5 % Conversión)
- Con **3.500 `PREMIUM`** y **1.500 `PREMIUM_PLUS`**, el ingreso neto mensual asciende a **~12.350 €/mes**.
- Descontando **~1.090 €/mes** de infraestructura cloud UE (`91,2 %` de margen bruto: **+11.260 €/mes**) y costes operativos ligeros (`5.500–8.000 €/mes` totales incluyendo infra), el EBITDA estimado se sitúa entre **+4.260 y +6.760 €/mes**.
- El punto de equilibrio (*break-even*) de infraestructura se alcanza con solo **~480 usuarios de pago (`0,48 %` de 100k MAU)** y el *payback* del CAPEX de Fase 1 se estima en **~11 meses** tras alcanzar ese volumen.

---

## 3. Estimación CAPEX / OPEX (EUR) y Comparativa frente a Proveedores

### 3.1. CAPEX de Desarrollo y Licencias de Tienda (`docs/12_estimacion_costes.md`)

- **Fase 1 (MVP España, 12 semanas, equipo profesional completo):** **61.400 €** *(alternativa bootstrap con desarrollo propio de fundador: ~4.000–6.000 € de desembolso en hardware de pruebas, servidores iniciales y revisión jurídica básica)*.
- **Fases 2 a 6 (50 semanas adicionales):** `54.000 €` (F2) + `44.000 €` (F3) + `42.000 €` (F4) + `56.000 €` (F5) + `84.000 €` (F6) = **280.000 €**.
- **CAPEX total acumulado Fases 1–6 (equipo completo):** **~341.400 €**.
- **Cuentas de publicación en tiendas:** Google Play Console (**25 USD** ≈ **23 €** pago único) y Apple Developer Program (**99 USD/año** ≈ **92 €/año**).

### 3.2. OPEX Mensual en la UE vs Proveedores Comerciales

Infraestructura propia en la UE basada en **Hetzner / OVHcloud + R2 / BunnyCDN** (Valhalla/OSRM, PostGIS, Redis, teselas vectoriales MapLibre) frente a APIs comerciales equivalentes:

| Escala | ROADGUARD Stack Propio UE | Google Maps Platform | Mapbox | TomTom | Ahorro ROADGUARD |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10.000 MAU** | **~237 €/mes** (`0,024 €/MAU`) | `1.300–3.500 €/mes` | `~2.760 €/mes` | `350–900 €/mes` | `> 75–90 %` |
| **100.000 MAU** | **~1.090 €/mes** (`0,011 €/MAU`) | `13.000–35.000+ €/mes` | `~27.600 €/mes` | `3.500–10.000+ €/mes` | **`> 95 %`** |
| **500.000 MAU** | **~4.040 €/mes** (`0,008 €/MAU`) | `65.000–175.000+ €/mes` | `~138.000 €/mes` | `18.000–50.000+ €/mes` | **`> 95 %`** |

---

## 4. CI/CD, Contenedores y Despliegue en Producción

### 4.1. Pipeline Automatizado en GitHub Actions (`.github/workflows/roadguard-ci.yml`)

El workflow `ROADGUARD GPS CI` (disparado en `push`/`pull_request` a `main` y `develop`, y `workflow_dispatch`) superó su **Run `#1` con los 3 jobs en verde**:

1. **`python-and-node-checks` (`ubuntu-latest`, Python 3.12 + Node 20):**
   - `node --check prototype/app.js` y `node --test tests/test_prototype_and_contracts.mjs tests/test_full_roadmap_structure.mjs` (`13/13`).
   - `python -m unittest discover -s tests -p "test_*.py" -v` (`29/29`, incluyendo `SYNTH-05`).
   - Validación YAML de `docs/api/openapi.yaml` con `PyYAML`.
2. **`android-build-and-test` (`ubuntu-latest`, JDK 17 Temurin):**
   - `./gradlew :core-navigation:test :road-ai:testDebugUnitTest :watchdog:testDebugUnitTest :app:assembleDebug --stacktrace` (`68/68` JUnit 5 + APK Debug).
   - Publicación de artefactos `android-unit-test-reports` y `roadguard-gps-debug-apk`.
3. **`ios-swift-verification` (`macos-latest`):**
   - `swift package dump-package`, `swift build` y `swift test` (`RoadGuardCoreTests`) dentro de `ios/`.
   - Verificación sintáctica de `ios/RoadGuardApp/*.swift` mediante `xcrun --sdk iphoneos swiftc -parse -target arm64-apple-ios16.0`.

### 4.2. Stack Docker Local / Staging (`docker-compose.yml` y `backend/Dockerfile`)

El repositorio incluye un entorno multi-servicio reproducible con `docker compose up --build`:
- **`postgres` (`postgis/postgis:16-3.4`):** inicializa automáticamente `backend/sql/schema_postgis.sql` con `pg_isready` healthcheck y volumen persistente `postgres_data`.
- **`redis` (`redis:7-alpine`):** persistencia AOF (`--appendonly yes`) y healthcheck `redis-cli ping`.
- **`roadguard-api` (Python 3.12-slim no-root `roadguard`):** expone puerto `8000`, espera a `postgres` y `redis` saludables, verifica `/health` cada `30 s` y configura `ROADGUARD_POSTGRES_DSN`, `ROADGUARD_REDIS_URL`, `ROADGUARD_JWT_SECRET` y `ROADGUARD_VALHALLA_URL` por variables de entorno.

### 4.3. Operación en Producción (Soberanía UE y Resiliencia)

- **Residencia de datos exclusivamente en la UE/EEE** (`eu-south-2` España, `eu-central-1` Frankfurt o `DE/FI`), sin transferencias internacionales no amparadas.
- **Backups y Continuidad (`docs/16_estrategia_despliegue.md`):** snapshots cifrados con **RPO $\le 15\text{–}60\text{ min}$** y **RTO $\le 30\text{ min}$**, rotación de secretos cada `90 días`, *rollback* `< 5 min` y *kill switch* de degradación segura para pausar `ROAD AI`, `PREDICT` o reportes comunitarios sin cortar la navegación ni los avisos esenciales.

---

## 5. Proceso de Publicación en Google Play Console y App Store Connect

### 5.1. Google Play Console (Android)
1. **Empaquetado y firma:** generar **Android App Bundle (`.aab`)** de `release` (`isMinifyEnabled = true`, `isShrinkResources = true`, `usesCleartextTraffic="false"`, URL HTTPS real) bajo **Play App Signing**.
2. **Privacidad y políticas críticas:**
   - Rellenar el formulario **Data Safety** declarando el enfoque *Edge-First* (cero venta de datos, sin historial permanente en servidor por defecto).
   - Justificar `FOREGROUND_SERVICE_LOCATION` (iniciado únicamente por acción del usuario) y, si se ofrece inicio automático Bluetooth, aportar pantalla previa prominente y vídeo demostrativo `<= 45 s` para `ACCESS_BACKGROUND_LOCATION`.
   - Declarar categoría **`Navigation`** y aportar capturas/evidencia verificada en **Android Auto Desktop Head Unit (`DHU`)**.
3. **Embudo de despliegue gradual:** `Internal Testing` $\rightarrow$ `Closed Testing` ($\ge 14\text{ días}$ antes del primer lanzamiento público) $\rightarrow$ `Open Testing` (validación OEM: Xiaomi HyperOS, Samsung OneUI, OPPO ColorOS) $\rightarrow$ `Production Staged Rollout` (`5 % -> 20 % -> 50 % -> 100 %`), con **freno automático** si la tasa *crash-free* cae de `99,5 %` o los ANR superan `0,30 %`.

### 5.2. App Store Connect (iOS y CarPlay)
1. **Declaración de Privacidad en App Store:** sin seguimiento publicitario (sin IDFA), justificación clara en `Info.plist` de ubicación, cámara (`ROAD AI` local), micrófono y Bluetooth.
2. **Entitlements vehiculares:** tramitar y vincular el *entitlement* oficial **`com.apple.developer.carplay-navigation`** en el portal de Apple Developer para habilitar `CarPlaySceneDelegate`.
3. **Validación y despliegue:** distribución interna/externa previa en **TestFlight** y publicación mediante **Phased Release de 7 días** (`1 % -> 2 % -> 5 % -> 10 % -> 20 % -> 50 % -> 100 %`) monitorizando Xcode Organizer.

---

## 6. Limitaciones Reales Pendientes antes de Producción

Para mantener transparencia técnica total, el estado actual presenta los siguientes elementos pendientes de cierre antes del lanzamiento comercial:

1. **APK Release y publicación de binarios por CLI / canal dedicado (límite de subida 50 MiB):** los portales web imponen límites de carga de archivo (p. ej. `50 MiB` en subida manual), por lo que la compilación firmada de `release` (`.apk` / `.aab`) y su publicación en GitHub Releases o Play Console debe ejecutarse mediante **CLI / API** (`gh release upload`, Fastlane o Gradle Play Publisher) con el *keystore* de producción fuera del repositorio. El artefacto de CI actual genera `roadguard-gps-debug-apk` (`http://127.0.0.1:8000/v1` para `adb reverse`).
2. **Restricciones OEM en Android físico (Xiaomi MIUI / HyperOS):** durante pruebas en dispositivo real se observó que MIUI/HyperOS bloquea la instalación de paquetes nuevos por `adb` (`INSTALL_FAILED_USER_RESTRICTED` salvo habilitar **«Instalar vía USB»** o instalar inicialmente desde `/sdcard/Download/` con revisión de Play Protect) y aplica restricciones agresivas de GNSS/energía en segundo plano (en el terminal de pruebas concreto también se documentó ausencia de fix por señal satelital baja `CN0 < 20 dB-Hz`).
3. **Pesos binarios `.tflite` de `ROAD AI`:** la arquitectura `CameraX` + `Google LiteRT` + gobernador térmico y el módulo de fusión están programados y probados en unidad, pero el repositorio **no** incluye pesos `.tflite` entrenados para la señalización española.
4. **Feeds en vivo de la UE y backend de producción:** el backend actual ejecuta el servidor HTTP estándar de Python 3.12 con conectores opt-in `--real-data` contra servicios públicos de desarrollo (Nominatim, OSRM, Overpass con límite de nodos). Producción requiere desplegar **FastAPI + PostgreSQL 16/PostGIS + Redis + instancia propia Valhalla/OSRM**, TLS 1.3 + Certificate Pinning SPKI y credenciales oficiales en directo de **DGT NAP, SCT, DT-GV y AEMET**.
5. **Pruebas en carretera real, mapas offline vectoriales y hardware iOS/CarPlay:** faltan campañas en conducción real con copiloto (audio TTS en marcha, orientación/zoom por velocidad, guía de carriles en el HUD, descarga real de teselas vectoriales offline de MapLibre y validación en iPhone/CarPlay físico).
6. **Alta de SKUs comerciales en Google Play Console y App Store Connect:** los clientes Android (`RoadGuardBillingManager`, Play Billing `7.1.1`) e iOS (`StoreKitSubscriptionManager`, StoreKit 2) consultan `roadguard_premium_monthly`, `roadguard_premium_annual`, `roadguard_premium_plus_monthly` y `roadguard_premium_plus_annual`; es necesario dar de alta y activar dichos productos de suscripción en ambas consolas (y configurar verificación de recibos servidor-a-servidor) para procesar cobros reales en producción.
