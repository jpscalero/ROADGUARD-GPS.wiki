# 07 · Android, Android Auto y Watchdog

> **Navegación:** [Inicio](Home) · [02 · Navegación GPS y Motor Espacial](02-Navegacion-GPS-y-Motor-Espacial) · [03 · Radar Intelligence y Señalización DGT](03-Radar-Intelligence-y-Senalizacion-DGT) · **07 · Android, Android Auto y Watchdog**

Esta página describe la arquitectura multimódulo de `android/`, las versiones exactas verificadas en compilación y CI, los servicios críticos en primer/segundo plano, la integración con Android Auto y OBD-II en modo solo lectura, el módulo auxiliar `:watchdog` y la guía completa de compilación y depuración USB.

---

## 1. Arquitectura Modular (`android/settings.gradle.kts`)

El proyecto Android se estructura en **cuatro módulos Gradle** con separación estricta entre lógica pura de navegación, visión local en memoria volátil, aplicación principal Compose/MapLibre y monitorización local de seguridad:

```mermaid
flowchart TB
    CORE[":core-navigation\nKotlin JVM · Geodesia, AlertFilterEngine,\nSpeedLimitEvaluator, Predict, TurnByTurn, OBD-II Parser"]
    ROADAI[":road-ai\nAndroid Library · CameraX + LiteRT,\nFrameDeduplicator, ThermalGovernor, Fusion"]
    APP[":app\nJetpack Compose + MapLibre 13.8.0 +\nLocationService + VoiceAlertEngine + CarAppService + OBD-II"]
    WATCHDOG[":watchdog\nMódulo auxiliar independiente · Sin permiso INTERNET\nWatchdogEngine + SecurityScanner + WatchdogService"]

    APP --> CORE
    APP --> ROADAI
    ROADAI --> CORE
```

| Módulo | Tipo Gradle | Paquete base | Tests JUnit 5 verificados | Responsabilidad clave |
| :--- | :--- | :--- | :---: | :--- |
| **`:core-navigation`** | `org.jetbrains.kotlin.jvm` | `com.roadguard.core` | **21** (`13` en `SpatialAndAlertEngineTest` + `8` en `RoadGuardPhase2To6CoreTest`) | Modelos compartidos, `SpatialMath`, `AlertFilterEngine`, `SpeedLimitEvaluator`, `TurnByTurnTracker`, `RoadGuardPredictEngine`, `VehicleProfileModels`, `SubscriptionModels` (`SubscriptionCatalog`, `BillingPeriod`, `EntitlementPolicy`) y `Obd2ReadOnlyParser`. |
| **`:road-ai`** | `com.android.library` | `com.roadguard.roadai` | **12** (`RoadAiEngineTest`) | Pipeline local en memoria volátil sin grabación: `RoadAiCameraAnalyzer`, `TrafficSignClassifier`, `FrameDeduplicator`, `ThermalGovernor` y `RoadAiFusionEngine`. |
| **`:app`** | `com.android.application` | `com.roadguard.gps` | Compilado en `:app:assembleDebug` | Interfaz Compose, mapa **MapLibre**, servicio GNSS (`RoadGuardLocationService`), voz (`VoiceAlertEngine`), repositorios DataStore/SHA-256, `RoadGuardBillingManager` (Play Billing `7.1.1`), `RoadGuardApiClient`, Android Auto (`car/`), OBD-II (`obd/`) y `NavigationViewModel`. |
| **`:watchdog`** | `com.android.application` | `com.roadguard.watchdog` | **35** (`WatchdogEngineTest`) | Monitor de seguridad local **sin permiso `INTERNET`** (`WatchdogEngine`, `AppRiskAnalyzer`, `SecurityScanner`, `WatchdogService`, `BootReceiver`, UI Compose propia). |

---

## 2. Versiones Verificadas del Stack Android

Confirmadas en `android/gradle/libs.versions.toml`, `android/gradle/wrapper/gradle-wrapper.properties`, `android/app/build.gradle.kts`, `android/road-ai/build.gradle.kts` y `android/watchdog/build.gradle.kts`:

| Componente | Versión verificada | Notas técnicas |
| :--- | :--- | :--- |
| **Kotlin + Compose Compiler Plugin** | `2.2.10` | `org.jetbrains.kotlin.plugin.compose` alineado con metadatos binarios `2.2.0` de MapLibre `13.8.0`. |
| **Android Gradle Plugin (AGP)** | `8.7.3` | Compatible con Gradle Wrapper `8.11.1`. |
| **Gradle Wrapper** | `8.11.1` | Ejecución reproducible en Windows (`gradlew.bat`) y Linux/macOS/CI (`gradlew`). |
| **JDK / Toolchain** | JDK `17` | `JavaVersion.VERSION_17` en todos los módulos. |
| **SDK Android** | `compileSdk = 35` · `targetSdk = 35` · `minSdk = 24` | Incluye soporte explícito de tipos de `ForegroundService` de Android 14/15 (`location` y `specialUse`). |
| **MapLibre Native Android SDK** | `13.8.0` | `org.maplibre.gl:android-sdk:13.8.0` — renderizado vectorial nativo independiente de proveedores propietarios. |
| **AndroidX Car App (Android Auto)** | `1.7.0` | `androidx.car.app:app` y `androidx.car.app:app-projected`. |
| **CameraX** | `1.4.1` | `camera-core`, `camera-camera2`, `camera-lifecycle` para `:road-ai`. |
| **Google LiteRT (TFLite)** | `1.0.1` | `com.google.ai.edge.litert:litert:1.0.1` en `:road-ai`. |
| **Jetpack Compose BOM** | `2025.02.00` | Material 3 + Icons Extended. |
| **Core / Activity / Coroutines / DataStore / Lifecycle** | `1.15.0` / `1.10.0` / `1.9.0` / `1.1.2` / `2.8.7` | Persistencia reactiva local y ciclos de vida de servicios. |
| **Google Play Billing (`billing-ktx`)** | `7.1.1` | `com.android.billingclient:billing-ktx:7.1.1` en `:app` (`RoadGuardBillingManager`); modo evaluación local exclusivo de `BuildConfig.DEBUG`. |
| **OkHttp / JUnit Jupiter** | `4.12.0` / `5.11.4` | Cliente HTTP y suite unitaria JUnit 5 (68 tests en total entre los tres módulos testeados). |

---

## 3. Servicios Core de Conducción en `:app`

### 3.1 `RoadGuardLocationService` (GNSS Continuo y Recuperación en Túneles)

Ubicado en `android/app/src/main/java/com/roadguard/gps/location/RoadGuardLocationService.kt`:
- Ejecuta un `ForegroundService` declarado con `FOREGROUND_SERVICE_TYPE_LOCATION` (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `ACCESS_BACKGROUND_LOCATION` opcional bajo consentimiento).
- Aplica intervalo mínimo `MIN_UPDATE_INTERVAL_MS = 1000L` y filtro de plausibilidad frente a saltos GNSS espurios (`MAX_PLAUSIBLE_SPEED_KMH = 240`, `MAX_ACCEPTABLE_ACCURACY_METERS = 75f`, `MIN_SPEED_FOR_BEARING_KMH = 8`).
- **Recuperación ante pérdida GNSS (p. ej. túneles urbanos M-30 Calle 30):** si transcurren `GNSS_LOSS_TIMEOUT_MS = 8000L` sin fijación válida, marca pérdida de señal en el estado observable sin detener el servicio y ejecuta reintentos de recuperación cada `GNSS_RECOVERY_RETRY_MS = 15_000L` (complementado opcionalmente con velocidad por OBD-II si está conectado).

### 3.2 `VoiceAlertEngine` (TTS `es-ES`, Prioridades y Audio Bluetooth)

Ubicado en `android/app/src/main/java/com/roadguard/gps/audio/VoiceAlertEngine.kt`:
- **Idioma nativo:** `TextToSpeech` configurado en español de España (`es-ES`).
- **Cola priorizada de 4 niveles:** `PriorityQueue<QueuedUtterance>` ordenada por `AlertPriority` (`CRITICAL_NAV_HAZARD`, `RELEVANT_SIGN`, `RADAR_AND_SPEED`, `SECONDARY_INFO`), interrumpiendo locuciones secundarias si entra un peligro crítico.
- **Anti-saturación:** ventana de supresión `REPEAT_SUPPRESSION_MS = 15_000L` para avisos repetidos.
- **Audio Focus:** solicita `AudioFocusRequest` con `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK` para atenuar música o pódcast durante la locución y restaurarlos al terminar.
- **Compatibilidad Bluetooth coche (`AudioOutputMode`):**
  - `AUTO_A2DP`: salida multimedia estándar / flujo A2DP.
  - `BLUETOOTH_HFP_SCO`: enrutamiento específico de canal voz manos libres cuando la radio del coche no está reproduciendo multimedia (`AudioDeviceInfo.TYPE_BLUETOOTH_SCO` con `setCommunicationDevice` en Android 12+/API 31+ o `startBluetoothSco` en versiones previas), añadiendo un pre-roll **`HFP_SCO_PREROLL_MS = 750L`** para evitar que el sistema del vehículo recorte la primera sílaba del aviso.
  - `PHONE_SPEAKER`: salida forzada por altavoz del teléfono.

### 3.3 `RoadGuardCarAppService` y `RoadGuardCarNavigationScreen` (Android Auto)

Ubicados en `android/app/src/main/java/com/roadguard/gps/car/`:
- Registrado en `AndroidManifest.xml` con `intent-filter` `androidx.car.app.CarAppService`, categoría `androidx.car.app.category.NAVIGATION`, permisos `androidx.car.app.NAVIGATION_TEMPLATES` y `androidx.car.app.ACCESS_SURFACE`, y descriptor `@xml/automotive_app_desc` (`<uses name="navigation" />`).
- `RoadGuardCarNavigationScreen` utiliza `NavigationTemplate` (`RoutingInfo`, `Step`, `TravelEstimate`, máximo 3 botones en `ActionStrip`) y `SurfaceCallback` de alto contraste, con refresco limitado (`TEMPLATE_THROTTLE_MS = 1000L`) y conectado al estado en vivo mediante `CarNavigationStateBridge`.
- **Seguridad en coche:** nunca proyecta vídeo ni el análisis de cámara `ROAD AI` en la pantalla del vehículo.
- **Validación de hosts:** en `debug` utiliza `HostValidator.ALLOW_ALL_HOSTS_VALIDATOR` para pruebas con el *Desktop Head Unit (DHU)*; en `release` aplica `androidx.car.app.R.array.hosts_allowlist_sample`.

### 3.4 `Obd2ReadOnlyService` + `Obd2ReadOnlyParser` (OBD-II Solo Lectura)

Implementado en `:core-navigation` (`Obd2ReadOnlyParser.kt`) y `:app` (`Obd2ReadOnlyService.kt`):
- Conexión Bluetooth SPP (`BLUETOOTH_SCAN` declarado con `usesPermissionFlags="neverForLocation"` y `BLUETOOTH_CONNECT`) exclusivamente bajo acción explícita del usuario.
- **Lista blanca estricta (`isAllowedOutboundCommand`) antes de escribir en el socket:**
  - Inicialización pasiva ELM327: `ATZ`, `ATE0`, `ATL0`, `ATS0`, `ATH0`, `ATSP0`.
  - PIDs de solo lectura del Modo `01`: `010D` (velocidad útil como respaldo en túneles), `010C` (RPM), `0105` (temperatura del refrigerante), `012F` (nivel de combustible) y `0142` (tensión del módulo de control).
- Cualquier comando de escritura en ECU, borrado de DTC (`04`) o actuación sobre el vehículo es **rechazado físicamente** antes de transmitirse.

---

## 4. Visión Local `:road-ai` (Resumen Operativo en Android)

El módulo `:road-ai` ejecuta inferencia en **memoria volátil sin grabación continua ni subida de vídeo**:
- **Integridad de modelo (`TrafficSignClassifier`):** el repositorio **no incluye archivos `.tflite` ni pesos binarios entrenados**; mientras no se cargue un modelo real cuantizado compatible, `isModelLoaded` permanece en `false`.
- **Estabilidad multi-frame (`FrameDeduplicator`):** exige `3` fotogramas coherentes (`DEFAULT_REQUIRED_COHERENT_FRAMES = 3`) para pasar de `UNVERIFIED` a `VISUAL_RECOGNIZED` y suprime duplicados en `35.0 m` / `20_000 ms`.
- **Gobernador térmico y de batería (`ThermalGovernor`):**
  - `< 38.0 °C`: `8.0 FPS` (`NOMINAL`).
  - `>= 38.0 °C` y `< 43.0 °C` (o estado térmico OS moderado): `3.0 FPS` (`THROTTLED`).
  - `>= 43.0 °C`, estado térmico severo o batería `< 15 %` sin carga: **suspende la cámara (`SUSPENDED`) manteniendo `isGpsProtected = true`** para no comprometer nunca la navegación GPS ni los avisos de voz.
- **Fusión contextual (`RoadAiFusionEngine`):** combina detección visual con mapa, comunidad, predicción e incidencias AEMET, manteniendo siempre `isAdvisoryOnly = true`, `takesVehicleControl = false` y `replacesPhysicalSign = false`.

---

## 5. Módulo Auxiliar `:watchdog` (`WatchdogEngine` — 35 Tests)

El módulo `:watchdog` (`android/watchdog/`) es un monitor local independiente de integridad y seguridad del dispositivo:

- **Aislamiento total de red:** su `AndroidManifest.xml` declara **cero permisos `INTERNET`**, garantizando que toda inspección permanece en el teléfono.
- **`SecurityScanner` y `AppRiskAnalyzer`:** analiza paquetes instalados (`QUERY_ALL_PACKAGES`), distingue apps de sistema/preinstaladas (`/system/`, `/product/`, `/vendor/`, `/odm/`, `/oem/`, `/preload/`, `/cust/`), detecta instaladores con `REQUEST_INSTALL_PACKAGES`, apps instaladas fuera de tienda oficial (`sideload`), posibles suplantaciones (`fakeBrand`), versiones anómalas (`anomalous_version`) y aplicaciones de riesgo conocido (`KNOWN_RISKY`).
- **`WatchdogEngine` (Kotlin puro, 35 tests en `WatchdogEngineTest.kt`):**
  - Calcula `securityScore` en `[0, 100]` restando penalizaciones de apps (tope `appsPenalty = 50`) y de ajustes del sistema (tope `settingsPenalty = 20`) y sumando crédito de confianza (`trustCredit`, `3` puntos por app de confianza hasta máx. `15`).
  - Emite alertas incrementales (`diff`) cuando cambia la huella o aparecen nuevos riesgos.
- **`WatchdogService` y `BootReceiver`:** servicio en primer plano (`foregroundServiceType="specialUse"`, subtipo `security_monitor`) con escaneo periódico cada `2` minutos más escucha dinámica de `PACKAGE_*` y `ACTION_USER_PRESENT`, y arranque tras reinicio (`BOOT_COMPLETED` / `LOCKED_BOOT_COMPLETED`).

---

## 6. Guía Completa de Compilación y Depuración USB

### 6.1 Preparación Portable del Entorno en Windows (`scripts/roadguard-env.ps1`)

Desde la raíz del repositorio en PowerShell:

```powershell
. .\scripts\roadguard-env.ps1
```

El script no depende de rutas personales fijas: respeta `JAVA_HOME`/`ANDROID_HOME` si ya existen o resuelve dinámicamente `$env:LOCALAPPDATA\RoadGuardTools\jdk17\jdk-17*` y `$env:LOCALAPPDATA\Android\Sdk`, añadiendo `platform-tools` y `cmdline-tools\latest\bin` al `PATH`.

### 6.2 Comandos de Pruebas y Compilación Gradle

En **Windows (PowerShell)**:
```powershell
cd android
.\gradlew.bat :core-navigation:test :road-ai:testDebugUnitTest :watchdog:testDebugUnitTest :app:assembleDebug --stacktrace
```

En **Linux / macOS / GitHub Actions** (`.github/workflows/roadguard-ci.yml`):
```bash
cd android
chmod +x ./gradlew
./gradlew :core-navigation:test :road-ai:testDebugUnitTest :watchdog:testDebugUnitTest :app:assembleDebug --stacktrace
```

Salida del APK de desarrollo:
- `android/app/build/outputs/apk/debug/app-debug.apk`

### 6.3 Política de Red (`debug` vs `release`) y Depuración USB (`adb reverse`)

| Variante | `BuildConfig.API_BASE_URL` | Política de texto plano (`cleartext`) |
| :--- | :--- | :--- |
| **`debug`** | `http://127.0.0.1:8000/v1` | `android/app/src/debug/res/xml/network_security_config.xml` fija `<base-config cleartextTrafficPermitted="false" />` y permite `cleartext` **únicamente** para `127.0.0.1` y `localhost`. |
| **`release`** | `https://api.roadguard.es/v1` | Sin excepción de texto plano (`HTTPS` estricto) y con `R8` / `shrinkResources` activos. |

Flujo completo contra el backend local en un teléfono Android conectado por USB:

```powershell
# Terminal 1 (raíz del repositorio): arrancar backend Python local en el puerto 8000
$env:PYTHONPATH = "backend"
python -m roadguard_api.server

# Terminal 2: crear túnel inverso USB e instalar el APK debug
adb reverse tcp:8000 tcp:8000
adb install -r android\app\build\outputs\apk\debug\app-debug.apk
```

Con `adb reverse tcp:8000 tcp:8000`, el cliente móvil en `debug` alcanza `http://127.0.0.1:8000/v1` directamente sobre el cable USB sin exponer tráfico en claro en la red Wi-Fi ni relajar la configuración de `release`.

---

> **Volver al índice:** [Inicio](Home) · [02 · Navegación GPS y Motor Espacial](02-Navegacion-GPS-y-Motor-Espacial) · [03 · Radar Intelligence y Señalización DGT](03-Radar-Intelligence-y-Senalizacion-DGT)
