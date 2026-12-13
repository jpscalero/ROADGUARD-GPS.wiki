# iOS, Apple CarPlay y Localización (Fase 6)

Navegación en la Wiki: [Inicio](Home) · [ROADGUARD PREDICT y ROAD AI](04-ROADGUARD-PREDICT-y-ROAD-AI)

La Fase 6 implementa el cliente nativo para el ecosistema Apple dentro de [`ios/`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/README.md) en **Swift 5.9+**, **SwiftUI**, **MapLibre Native iOS**, **CoreLocation**, **AVSpeechSynthesizer** y **Apple CarPlay (`CarPlay.framework`)**, manteniendo paridad funcional y normativa con Android (`:core-navigation`).

---

## 1. Estructura del Paquete SwiftPM `RoadGuardCore` y Capa App

Definido en [`ios/Package.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Package.swift) (`swift-tools-version: 5.9`, `defaultLocalization: "es"`, plataformas `.iOS(.v16)` y `.macOS(.v13)`):

```text
ios/
├── Package.swift                               # Swift Package puro Foundation (sin binarios externos)
├── Sources/RoadGuardCore/                      # Núcleo determinista multiplataforma (iOS + macOS)
│   ├── RoadModels.swift                        # Enums, modelos viales, Predict y OBD-II
│   ├── SpatialMath.swift                       # Haversine, proyección en polilínea y curvatura de Menger
│   ├── SpeedLimitEvaluator.swift               # Márgenes 0/3/5/10/15, histéresis 2 km/h y regla RV-01
│   ├── AlertFilterEngine.swift                 # Anti-paralelas, sentido, cooldown y geo-compliance ES/FR/DE/CH
│   ├── RoadGuardPredictEngine.swift            # Evaluación de riesgo de corredor etiquetada como INFERRED
│   ├── Obd2ReadOnlyParser.swift                # Parser ELM327 estrictamente de solo lectura
│   └── SubscriptionModels.swift                # Catálogo FREE/PREMIUM/PREMIUM_PLUS y EntitlementPolicy
├── Tests/RoadGuardCoreTests/
│   └── RoadGuardCoreTests.swift                # 6 tests XCTest (espacial, Predict, OBD-II y suscripciones)
└── RoadGuardApp/                               # Aplicación SwiftUI + Servicios + Apple CarPlay
    ├── Info.plist                              # Escena CarPlay, permisos y 5 idiomas CFBundleLocalizations
    ├── RoadGuardApp.swift                      # Entrada @main SwiftUI y TabView de 5 pestañas
    ├── AppViewModel.swift                      # Estado compartido @MainActor, paleta y modo DEMO M-30
    ├── LocationManagerService.swift            # CLLocationManager automotriz + watchdog de túneles
    ├── VoiceAlertService.swift                 # AVSpeechSynthesizer + AVAudioSession (.duckOthers)
    ├── MapLibreMapView.swift                   # UIViewRepresentable MapLibre iOS + fallback MapKit/offline
    ├── NavigationView.swift                    # HUD de conducción, velocímetro tabular y disco R-301 / "--"
    ├── SearchRoutesView.swift                  # Comparador de 3 rutas, ZBE y bloqueo > 10 km/h
    ├── SettingsView.swift                    # Perfiles, márgenes, distancias, idioma, tema, planes y país
    ├── StoreKitSubscriptionManager.swift       # Gestor StoreKit 2 (#if canImport(StoreKit)) con SKUs oficiales
    ├── SubscriptionsView.swift                 # Pantalla de suscripciones Mensual/Anual, matriz y restauración
    ├── PrivacyView.swift                     # Controles opt-in RGPD, exportación Art. 20 y borrado Art. 17
    ├── CarPlaySceneDelegate.swift              # CPTemplateApplicationSceneDelegate oficial
    └── Resources/Localizable.xcstrings         # String Catalog: 77 claves en es-ES, ca, eu, gl y en
```

---

## 2. Paridad y Diferencias Exactas: `:core-navigation` (Kotlin) vs `RoadGuardCore` (Swift)

| Módulo / Motor | Kotlin (`android/core-navigation/`) | Swift (`ios/Sources/RoadGuardCore/`) | Paridad y diferencias exactas verificadas en código |
| :--- | :--- | :--- | :--- |
| **Modelos de dominio** | [`RoadModels.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/RoadModels.kt) | [`RoadModels.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/RoadModels.swift) | **Paridad 1:1** en enums (`EnforcementCategory`, `SpeedLimitKind`, `SignCategory`, `SourceKind`, `VerificationState`, `AlertPriority`, `RoadProfile`, `GeoCountry`, `AudioOutputMode`) y structs/data classes (`GeoPoint`, `RoadElement`, `ActiveAlert`, `SpeedEvaluation`, `AlertPreferences`, `SegmentProjection`, `RouteProjection`). iOS incluye además `HeadingProjection`, `RoadPredictAssessment` y los tipos OBD-II dentro de `RoadModels.swift` (en Android se reparten en `RoadPredictModels.kt` y `Obd2ReadOnlyParser.kt`). |
| **Geodesia espacial** | [`SpatialMath.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/SpatialMath.kt) | [`SpatialMath.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/SpatialMath.swift) | **Paridad exacta:** `earthRadiusMeters = 6_371_000.0`, `metersPerDegreeLat = 111_320.0`, `haversineMeters`, `normalizeBearingDegrees`, `initialBearingDegrees`, `angularDifferenceDegrees`, `distancePointToSegmentMeters`, `projectOntoPolyline`, `totalPolylineLengthMeters` y `projectOntoHeadingVector`. En iOS `mengerCurvature` y `mengerRadiusMeters` forman parte de `SpatialMath.swift`; en Android residen en `RoadGuardPredictEngine.kt`. |
| **Evaluador de velocidad (`RV-01`)** | [`SpeedLimitEvaluator.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/SpeedLimitEvaluator.kt) | [`SpeedLimitEvaluator.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/SpeedLimitEvaluator.swift) | **Paridad exacta:** márgenes permitidos `[0, 3, 5, 10, 15]` km/h, histéresis de `2` km/h, precedencia `TEMPORARY > VARIABLE > SPECIFIC > GENERAL > UNKNOWN` (`resolveHighestPriorityLimit`) y prohibición estricta de inventar límites o emitir excesos cuando `limitKind == .UNKNOWN` o `limitKmh <= 0`. |
| **Filtro de alertas y geo-cumplimiento** | [`AlertFilterEngine.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/AlertFilterEngine.kt) | [`AlertFilterEngine.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/AlertFilterEngine.swift) | **Paridad exacta:** corredor lateral de `15.0 m` (`MOTORWAY`/`DUAL_CARRIAGEWAY`) o `22.0 m` (resto), máx. vehículo-ruta `45.0 m`, tolerancia angular `<= 35.0°` (`<= 45.0°` en curva a `>= 8 km/h`), distancias `[100, 150, 250, 300, 500, 750, 1000, 1500, 2000]` m + modo `Automático` (`150..1200 m`), clúster dedup `85.0 m` y `<= 30.0°`, orden `OFFICIAL > OPEN_MAP > COMMUNITY > VISUAL_AI > INFERRED`, confianza mínima no oficial `0.40`, cooldown `20 s`, cumplimiento `ES`/`FR` (*Zona de peligro*)/`DE` (bloquea `RADAR` y `CAMERA`)/`CH` (bloquea todo `enforcementCategory`) y mensajes en español equivalentes. |
| **Motor predictivo (`PREDICT`)** | [`RoadGuardPredictEngine.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/RoadGuardPredictEngine.kt) | [`RoadGuardPredictEngine.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/RoadGuardPredictEngine.swift) | **Paridad de principios + diferencia de modelo:** ambos usan curvatura de Menger e imponen `INFERRED` sin inventar radares ni límites. Android devuelve una lista cronológica de eventos (`evaluateCorridor` -> `List<PredictEvent>`: curvas `<= 180 m`, pendientes por altitud real, túneles, puentes, obras, entradas urbanas, transiciones de límite). iOS devuelve una evaluación global del corredor (`assessUpcomingCorridor` -> `RoadPredictAssessment`: radio `< 350 m` con adherencia seca `0.28`/húmeda `0.16`, corredor INVIVE, densidad histórica y clima AEMET) convertible vía `buildInferredRoadElement(...)`. |
| **Parser OBD-II solo lectura** | [`Obd2ReadOnlyParser.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/Obd2ReadOnlyParser.kt) | [`Obd2ReadOnlyParser.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/Obd2ReadOnlyParser.swift) | **Paridad de seguridad + PIDs específicos:** ambos bloquean escritura, borrado de DTC (`04`), cabeceras (`ATSH7E0`) y tramas UDS (`2E`/`2F`/`31`), y decodifican `010D` (km/h), `010C` (RPM) y `0105` (refrigerante) tras `ATZ/ATE0/ATL0/ATS0/ATH0/ATSP0`. Android incluye además `012F` (nivel combustible) y `0142` (voltaje módulo); iOS añade `ATRV` (voltaje texto) y `0100` (máscara PIDs) devolviendo `Obd2ParseOutcome.failure(..., shouldFallbackToGnss: true)` ante `WRITE_COMMAND_BLOCKED`, `NO_DATA`, `BUS_OR_CAN_ERROR`, `UNABLE_TO_CONNECT` o `MALFORMED_RESPONSE`. |
| **Turn-by-Turn, Vehículos y Planes** | [`TurnByTurnTracker.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/TurnByTurnTracker.kt) · [`VehicleProfileModels.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/VehicleProfileModels.kt) · [`SubscriptionModels.kt`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/android/core-navigation/src/main/kotlin/com/roadguard/core/SubscriptionModels.kt) | [`SubscriptionModels.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Sources/RoadGuardCore/SubscriptionModels.swift) · `AppViewModel.swift` · `SearchRoutesView.swift` · `StoreKitSubscriptionManager.swift` | **Paridad 1:1 en suscripciones:** ambos núcleos definen `SubscriptionCatalog` (`FREE` `0,00 €`, `PREMIUM` `2,99 €/mes` o `24,99 €/año`, `PREMIUM_PLUS` `5,99 €/mes` o `49,99 €/año`), límites de vehículos (`1`, `3`, ilimitados) y `EntitlementPolicy` (seguridad esencial 100 % abierta en `FREE`), conectando Play Billing `7.1.1` en Android y **StoreKit 2** (`StoreKitSubscriptionManager`) en iOS. El cálculo turn-by-turn/ZBE en iOS se gestiona en `AppViewModel` y `SearchRoutesView`. |

---

## 3. Capa de Aplicación SwiftUI y Servicios Nativos (`ios/RoadGuardApp/`)

### 3.1 Integración con `MapLibre Native iOS` (`MapLibreMapView`)

Implementado en [`MapLibreMapView.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/MapLibreMapView.swift):

- **Compilación condicional escalonada:**
  1. `#if canImport(MapLibre) && canImport(UIKit)`: envuelve `MLNMapView` mediante `UIViewRepresentable`, ajusta cámara 3D orientada al rumbo (`MLNMapCamera`, `altitude: 650`, `pitch: 35` cuando hay `bearingDegrees` y `0` en reposo) y dibuja la polilínea activa con `MLNShapeSource` + `MLNLineStyleLayer` (`5.5 pt`, color `#22D3EE` en modo oscuro / `#0369A1` en claro).
  2. `#elseif canImport(MapKit) && canImport(UIKit)`: respaldo con `MKMapView` si el target de Xcode no enlaza todavía el binario de MapLibre.
  3. `#else`: placeholder SwiftUI con coordenadas monoespaciadas.
- **Estilos Día / Noche / Offline:**
  - **Día online:** `https://tiles.openfreemap.org/styles/liberty`.
  - **Noche online:** genera estilo JSON local `roadguard-osm-night` usando `https://tile.openstreetmap.org/{z}/{x}/{y}.png` atenuado (`raster-opacity: 0.44`, `raster-saturation: -0.65`, `raster-brightness-max: 0.65`, `raster-contrast: 0.20`) sobre fondo `#0B0F14`.
  - **Sin conexión o fallo (`mapViewDidFailLoadingMap`):** degrada limpiamente a `roadguard-offline-base` manteniendo operativos el mapa base, el velocímetro y las alertas.
- **Atribución y ergonomía:** mantiene siempre visible `© OpenStreetMap contributors` y el botón táctil de recentrado de **`56 × 56 pt`**.

### 3.2 `LocationManagerService` y `VoiceAlertService`

- **[`LocationManagerService.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/LocationManagerService.swift):**
  - Configura `CLLocationManager` con `kCLLocationAccuracyBestForNavigation`, `.automotiveNavigation`, `distanceFilter = kCLDistanceFilterNone` y `pausesLocationUpdatesAutomatically = false`.
  - Verifica `"location"` en `UIBackgroundModes` de `Info.plist` para activar `allowsBackgroundLocationUpdates = true` y `showsBackgroundLocationIndicator = true`.
  - Filtro anti-*multipath*: descarta `horizontalAccuracy < 0`, marca señal perdida con `horizontalAccuracy > 75.0 m`, rechaza velocidades implícitas `> 240 km/h` y congela el rumbo por debajo de `8 km/h`.
  - Watchdog cada `2.0 s`: activa `isGpsSignalLost = true` tras `8.0 s` sin fix válido e invoca `attemptTunnelRecovery()` tras `16.0 s`.
- **[`VoiceAlertService.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/VoiceAlertService.swift):**
  - Sintetiza mediante `AVSpeechSynthesizer` y `AVAudioSession` (`.playback`, `.voicePrompt`/`.voiceChat`, `[.duckOthers, .interruptSpokenAudioAndMixWithOthers]`) con modos `AUTO_A2DP`, `BLUETOOTH_HFP_SCO` y `PHONE_SPEAKER`.
  - Ordena la cola por las 4 prioridades (`AlertPriority`), suprime repeticiones durante `15.0 s`, interrumpe avisos de menor prioridad si entra una emergencia superior (`priority < active.priority`) y selecciona la voz TTS acorde al idioma activo (`es-ES`, `ca-ES`, `eu-ES`, `gl-ES`, `en-GB`).

### 3.3 Pantallas SwiftUI, ZBE y Privacidad RGPD

- **[`AppViewModel.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/AppViewModel.swift) y [`RoadGuardApp.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/RoadGuardApp.swift):** singleton `@MainActor` compartido entre iPhone y CarPlay; paleta *Copiloto Técnico de Precisión* (**«Noche Asfalto»** `#0B0F14` / **«Día Solar»** `#F4F6F9`), bloqueo automático de edición en marcha (`isDrivingLocked = currentSpeedKmh > 10`) y corredor `DEMO` sintético M-30 (6 frames con túnel y tramo `UNKNOWN`).
- **[`NavigationView.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/NavigationView.swift):** velocímetro `.monospacedDigit()`, disco DGT `R-301` (amarillo en `TEMPORARY`, `--` discontinuo en `UNKNOWN`), máximo **2 alertas simultáneas** (`activeAlerts.prefix(2)`), tarjeta `INFERIDO · ROADGUARD PREDICT` y controles de `>= 64 pt`.
- **[`SearchRoutesView.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/SearchRoutesView.swift), [`SettingsView.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/SettingsView.swift) y [`SubscriptionsView.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/SubscriptionsView.swift):** comparador de hasta 3 rutas con selector de distintivo DGT (`0`, `ECO`, `C`, `B`, `Sin distintivo`), perfiles viales (`URBAN`, `CONVENTIONAL`, `DUAL_CARRIAGEWAY`, `MOTORWAY`, `NIGHT`, `CUSTOM`), márgenes, distancias, país normativo, diagnóstico OBD-II solo lectura y gestión de suscripciones StoreKit 2 ([`StoreKitSubscriptionManager.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/StoreKitSubscriptionManager.swift)).
- **[`PrivacyView.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/PrivacyView.swift):** todos los toggles RGPD (`localHistoryOptIn`, `continuousBackgroundOptIn`, `anonymousTelemetryOptIn`) desactivados por defecto; exportación JSON legible por máquina (`buildGdprExportJson()`, Art. 20 RGPD) y borrado inmediato del dispositivo (`clearLocalHistory()`, Art. 17 RGPD).

---

## 4. Flujo `CarPlaySceneDelegate` (`CPMapTemplate` y `CPNavigationSession`)

Configurado en [`Info.plist`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/Info.plist) mediante `UIApplicationSupportsMultipleScenes = true`, `CPTemplateApplicationSceneSessionRoleApplication` (`CPTemplateApplicationScene`, `CarPlayConfiguration`, `$(PRODUCT_MODULE_NAME).CarPlaySceneDelegate`) y `UIBackgroundModes` (`location`, `audio`), e implementado en [`CarPlaySceneDelegate.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/CarPlaySceneDelegate.swift) bajo `#if canImport(CarPlay)`:

```mermaid
sequenceDiagram
    participant CP as "Apple CarPlay"
    participant DEL as "CarPlaySceneDelegate"
    participant VM as "AppViewModel.shared"
    participant CORE as "RoadGuardCore"

    CP->>DEL: templateApplicationScene(_:didConnect:to:)
    DEL->>DEL: buildMapTemplate() [Silenciar/Voz, DEMO, Centrar]
    DEL->>CP: interfaceController.setRootTemplate(mapTemplate)
    DEL->>VM: Combine ($activeAlerts, $nextManeuverText, distancias)

    loop Bucle de navegacion (GNSS o DEMO)
        VM->>CORE: SpeedLimitEvaluator + AlertFilterEngine (ES/FR/DE/CH)
        VM-->>DEL: Emite maniobra, estimaciones y topAlert
        alt Ruta o DEMO activa y navigationSession == nil
            DEL->>CP: mapTemplate.startNavigationSession(for: CPTrip)
        end
        DEL->>CP: session.upcomingManeuvers = [CPManeuver]
        DEL->>CP: mapTemplate.update(CPTravelEstimates, for: session.trip)
        opt alert.id != lastDisplayedAlertId
            DEL->>CP: mapTemplate.present(CPNavigationAlert, duration: 6.0 s)
        end
    end

    CP->>DEL: templateApplicationScene(_:didDisconnectInterfaceController:from:)
    DEL->>CP: navigationSession?.finishTrip() y cancelacion Combine
```

**Cumplimiento estricto de las guías Apple CarPlay:**
- Emplea únicamente plantillas certificadas (`CPMapTemplate`, `CPBarButton`, `CPTrip`, `CPRouteChoice`, `CPNavigationSession`, `CPManeuver`, `CPTravelEstimates`, `CPNavigationAlert`).
- Prohibida cualquier entrada de texto en marcha o proyección de cámara/vídeo de `ROAD AI` en la pantalla del vehículo.
- Distingue claramente `"Cámara tráfico (NO radar)"`, `"Control / ZBE"` y `"Radar · Límite X km/h"`, adaptándose en Francia (`FR`) a `"Zona de peligro"`.

---

## 5. Localización Multilingüe (`Localizable.xcstrings`)

El catálogo [`ios/RoadGuardApp/Resources/Localizable.xcstrings`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/Resources/Localizable.xcstrings) define **`sourceLanguage = "es-ES"`** y contiene **`77` claves** (`extractionState: "manual"`) traducidas al 100 % en los **5 idiomas** declarados en `CFBundleLocalizations` de `Info.plist`:

| Código | Idioma | Cobertura en `Localizable.xcstrings` | Voz TTS en `VoiceAlertService` |
| :--- | :--- | :---: | :---: |
| `es-ES` | Castellano (España) | `77 / 77` claves (idioma base) | `es-ES` |
| `ca` | Català | `77 / 77` claves | `ca-ES` |
| `eu` | Euskara | `77 / 77` claves | `eu-ES` |
| `gl` | Galego | `77 / 77` claves | `gl-ES` |
| `en` | English | `77 / 77` claves | `en-GB` |

---

## 6. Verificación en GitHub Actions (`macos-latest`) y Requisitos Pendientes

### Verificación Real Ejecutada en CI (`macos-latest`)

Dado que el desarrollo en Windows no dispone de `Xcode`, la validación Swift/iOS se ejecuta en [`.github/workflows/roadguard-ci.yml`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/.github/workflows/roadguard-ci.yml) mediante el job **`ios-swift-verification` (`runs-on: macos-latest`)**:

- **Ejecución verificada:** workflow `ROADGUARD GPS CI` (run `49039106274`, commit `98aa31d`, `2026-12-12T23:15:54Z`) completado con resultado **`success`** en el job **`iOS Swift Package & Syntax Verification (Fase 6)`**.
- **Comprobaciones pasadas en `macos-latest`:**
  1. `swift package dump-package` dentro de `ios/`.
  2. `swift build` de la librería `RoadGuardCore`.
  3. `swift test` ejecutando los `6` tests `XCTest` de [`RoadGuardCoreTests.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/Tests/RoadGuardCoreTests/RoadGuardCoreTests.swift) (`SpatialMath`, `AlertFilterEngine`, `SpeedLimitEvaluator`, `RoadGuardPredictEngine`, `Obd2ReadOnlyParser` y `SubscriptionCatalog`/`EntitlementPolicy`).
  4. `xcrun --sdk iphoneos swiftc -parse -sdk "$SDK_PATH" -target arm64-apple-ios16.0` sobre todos los ficheros Swift de `ios/RoadGuardApp/` (verificando sintaxis UIKit/SwiftUI/CarPlay contra el SDK real de iOS).

### Requisitos Restantes para Xcode y Apple CarPlay en Dispositivo Físico

1. **Entorno macOS + Xcode 15.4+:** crear o generar el proyecto de aplicación iOS enlazando el paquete local `ios/` (`RoadGuardCore`) y la dependencia **MapLibre Native iOS** (`https://github.com/maplibre/maplibre-gl-native-distribution`) en el target `RoadGuardApp` para activar el renderizado `MLNMapView` en [`MapLibreMapView.swift`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/ios/RoadGuardApp/MapLibreMapView.swift).
2. **Capabilities del target:** apuntar a `RoadGuardApp/Info.plist` y habilitar `Background Modes` (`Location updates` y `Audio, AirPlay, and Picture in Picture`).
3. **Entitlement de Apple CarPlay:** solicitar en **Apple Developer > Account > CarPlay Entitlement Request** la aprobación manual de `com.apple.developer.carplay-navigation` (categoría *Navigation*), asociar el **Provisioning Profile** generado al archivo `.entitlements` del target y ejecutar pruebas en el **CarPlay Simulator** de Xcode (`I/O > External Displays > CarPlay`) y en unidad vehicular real (`QA-CAR-01`).
