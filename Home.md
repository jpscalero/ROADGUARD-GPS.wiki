![ROADGUARD GPS Banner](https://raw.githubusercontent.com/jpscalero/ROADGUARD-GPS/main/docs/assets/roadguard-banner.svg)

# ROADGUARD GPS — Wiki Oficial (Ultimate Edition 2.0)

Bienvenido a la documentación viva de **ROADGUARD GPS**, una plataforma modular de navegación GPS, inteligencia vial, anticipación preventiva (`ROADGUARD PREDICT`) y visión local en dispositivo (`ROAD AI`) diseñada específicamente para la red viaria y normativa de **España** (`es-ES`, con localización base `ca`, `eu`, `gl` y `en`).

> **Principio rector irrenunciable:**  
> *Ninguna alerta digital, dato predictivo ni detección visual sustituye jamás a la señalización física vertical, horizontal o circunstancial vigente en la vía ni a las indicaciones de los agentes de la autoridad (art. 18 del Reglamento General de Circulación).*

---

## 1. Filosofía de Producto (Parte 1)

ROADGUARD GPS nace bajo el enfoque **«Copiloto Técnico de Precisión»** con cuatro pilares estrictos:

1. **Fiabilidad verificable y política anti-invención (`RV-01`..`RV-06`):** Si un tramo carece de límite verificado, se muestra `--` (`Límite desconocido`) sin inventar cifras. Gasolineras, puntos de carga y aparcamientos no inventan precios ni plazas libres sin telemetría real.
2. **Transparencia epistémica del dato:** Todo elemento vial conserva su origen (`OFFICIAL`, `OPEN_MAP`, `COMMUNITY`, `INFERRED`, `VISUAL_AI`) y estado de verificación (`Confirmado`, `Pendiente`, `Inferido`), con separación visual estricta entre `RADAR` (cinemómetro) y `CAMERA` (cámara CCTV que no mide velocidad).
3. **Privacidad desde el diseño (`RGPD / LOPDGDD`):** Sin grabación continua ni historial permanente por defecto; `ROAD AI` procesa al 100 % en local sin subir vídeo a servidores; `OBD-II` opera estrictamente en modo solo lectura; recorte de trazas `±300 m` y exportación/supresión inmediata bajo control del conductor.
4. **Seguridad vial esencial siempre gratuita y sin distracciones (`art. 18 RGC` / `art. 13.6 LTSV`):** Cero anuncios en conducción, cero muros de pago sobre alertas críticas y bloqueo automático de formularios y ajustes al superar la velocidad de marcha.

---

## 2. Estado Real Verificado

| Área / Pipeline | Estado | Evidencia verificada | Requisitos externos / alcance |
|---|---|---|---|
| **CI Run `#1` (GitHub Actions — `roadguard-ci.yml`)** | **`success` (3/3 jobs)** | `Python, Node & OpenAPI` (`success`) · `Android Core, ROAD AI & Debug APK Build` (`success`) · `iOS Swift Package & Syntax Verification` (`success`) | Ejecutado en GitHub Actions (`ubuntu-latest` y `macos-latest`) |
| **Documentación de Diseño (Entregables `01`–`16`)** | Completado | `16` documentos normativos y técnicos en `docs/` + contrato OpenAPI `3.1.0` (`25` paths, `47` esquemas) validado con `PyYAML` | — |
| **Backend Python `3.12` (`backend/roadguard_api/`)** | Probado en local y CI | `29/29` pruebas `unittest` (`tests/test_*.py`), servidor REST + SSE, A* con gálibo/ZBE, `ROADGUARD PREDICT`, Trust Engine, catálogo y restauración de suscripciones (`/v1/subscriptions/catalog`, `/restore`), paquetes offline `gzip + SHA-256` y modo `--real-data` | Despliegue productivo con PostgreSQL/PostGIS, Valhalla/OSRM y feeds en vivo DGT NAP / AEMET |
| **Prototipo Web Offline (`prototype/`)** | Completado y probado | `13/13` tests Node (`8/8` `test_prototype_and_contracts.mjs` + `5/5` `test_full_roadmap_structure.mjs`) + `node --check prototype/app.js` + `0` dependencias externas | Datos ficticios de demostración etiquetados explícitamente |
| **Android (`:core-navigation`, `:road-ai`, `:watchdog`, `:app`)** | Compilado y probado | `68/68` tests unitarios JUnit 5 (`21/21` `:core-navigation:test`, `12/12` `:road-ai:testDebugUnitTest`, `35/35` `:watchdog:testDebugUnitTest`), Google Play Billing `7.1.1` (`RoadGuardBillingManager`) y `:app:assembleDebug` (`BUILD SUCCESSFUL`) | SKUs activos en Play Console para cobro en `release`, pesos `.tflite` entrenados para `ROAD AI`, desbloqueo USB en dispositivo físico y pruebas en campo con copiloto |
| **iOS + Apple CarPlay (`ios/`)** | Código fuente y CI | `RoadGuardCore` (incl. `SubscriptionModels.swift`), `StoreKitSubscriptionManager.swift` (StoreKit 2), `SubscriptionsView.swift`, `CarPlaySceneDelegate`, `6` tests `XCTest` y `77` claves en `Localizable.xcstrings` (`5` idiomas) verificados en CI | Vinculación Xcode con MapLibre Native iOS, SKUs en App Store Connect y *entitlement* CarPlay de Apple |

---

## 3. Diagrama de Arquitectura

![Diagrama de Arquitectura ROADGUARD GPS](https://raw.githubusercontent.com/jpscalero/ROADGUARD-GPS/main/docs/assets/roadguard-architecture.svg)

---

## 4. Índice Completo de la Wiki (12 Páginas)

### Bloque I — Visión y Arquitectura
| Página | Contenido principal |
|---|---|
| [01 — Arquitectura y Módulos](01-Arquitectura-y-Modulos) | Arquitectura híbrida *offline-first*, justificación nativa (Kotlin/Swift vs. multiplataforma), 11 módulos e infraestructura Docker. |
| [05 — Fuentes de Datos y Sistema de Confianza](05-Fuentes-de-Datos-y-Sistema-de-Confianza) | DGT NAP (DATEX II v3.7), SCT Cataluña, DT-GV Euskadi, OSM `ES:*`, AEMET CAP v1.2, política `RV-01`..`RV-06` y Trust Engine de 7 factores. |
| [06 — Modelo de Datos y Referencia API](06-Modelo-de-Datos-y-Referencia-API) | Las 16 entidades independientes en PostgreSQL/PostGIS, separación `RADAR`/`CAMERA`/`CONTROL` y contrato OpenAPI `3.1.0` (`REST + SSE`). |

### Bloque II — Inteligencia Vial y Navegación
| Página | Contenido principal |
|---|---|
| [02 — Navegación GPS y Motor Espacial](02-Navegacion-GPS-y-Motor-Espacial) | Proyección espacial anti-paralelas (`SpatialMath`), evaluador de límites con histéresis (`SpeedLimitEvaluator`), `TurnByTurnTracker`, enrutamiento ZBE y paquetes offline `SHA-256`. |
| [03 — Radar Intelligence y Señalización DGT](03-Radar-Intelligence-y-Senalizacion-DGT) | Taxonomía estricta `RADAR` vs `CAMERA` CCTV vs `CONTROL`, señales `ES:*`, ZBE (`R-120`) y cumplimiento geo-legal (`ES`/`FR`/`DE`/`CH`). |
| [04 — ROADGUARD PREDICT y ROAD AI](04-ROADGUARD-PREDICT-y-ROAD-AI) | Curvatura de Menger, pendiente y transiciones (`INFERRED`), más pipeline `CameraX` + `LiteRT` local, gobernador térmico y fusión contextual. |

### Bloque III — Plataformas Cliente
| Página | Contenido principal |
|---|---|
| [07 — Android, Android Auto y Watchdog](07-Android-Android-Auto-y-Watchdog) | Módulos `:core-navigation`, `:road-ai`, `:watchdog`, `:app` con Jetpack Compose + MapLibre `13.8.0`, `CarAppService` y OBD-II solo lectura. |
| [08 — iOS, Apple CarPlay y Localización](08-iOS-Apple-CarPlay-y-Localizacion) | Paquete `RoadGuardCore`, vistas SwiftUI, `LocationManagerService`, `CarPlaySceneDelegate` y localización en 5 idiomas (`Localizable.xcstrings`). |
| [09 — UX/UI, Prototipo y Personalización](09-UX-UI-Prototipo-y-Personalizacion) | Sistema visual «Copiloto Técnico de Precisión», 18 pantallas (Parte 17.2), bloqueo en conducción, perfiles de vía y prototipo web 100 % offline. |

### Bloque IV — Seguridad, QA y Operaciones
| Página | Contenido principal |
|---|---|
| [10 — Privacidad, RGPD, Seguridad y Marco Legal](10-Privacidad-RGPD-Seguridad-y-Marco-Legal) | Marco `art. 13.6 LTSV`, `art. 18 RGC`, `LO 4/2015`, geo-compliance, RGPD/LOPDGDD, OBD-II solo lectura y política *Clean-Room*. |
| [11 — Pruebas, Calidad y Métricas](11-Pruebas-Calidad-y-Metricas) | Suites Python (`29/29`), Node (`13/13`), Android JUnit 5 (`68/68`), GitHub Actions CI y corredores `SYNTH-*`. |
| [12 — Roadmap, Costes, Despliegue y Publicación](12-Roadmap-Costes-Despliegue-y-Publicacion) | Fases 1–6 con *Phase-Gates*, estimación de costes EUR, despliegue UE en Docker y guía de publicación en Google Play y App Store. |

---

## 5. Guía Rápida de Navegación

- **Evaluadores de producto y UX:** empieza por [09 — UX/UI, Prototipo y Personalización](09-UX-UI-Prototipo-y-Personalizacion) y prueba `prototype/index.html` directamente en navegador sin conexión.
- **Desarrolladores Backend y Datos:** consulta [01 — Arquitectura y Módulos](01-Arquitectura-y-Modulos), [05 — Fuentes de Datos y Sistema de Confianza](05-Fuentes-de-Datos-y-Sistema-de-Confianza) y [06 — Modelo de Datos y Referencia API](06-Modelo-de-Datos-y-Referencia-API).
- **Desarrolladores Mobile (Android / iOS):** revisa [02 — Navegación GPS y Motor Espacial](02-Navegacion-GPS-y-Motor-Espacial), [04 — ROADGUARD PREDICT y ROAD AI](04-ROADGUARD-PREDICT-y-ROAD-AI), [07 — Android, Android Auto y Watchdog](07-Android-Android-Auto-y-Watchdog) y [08 — iOS, Apple CarPlay y Localización](08-iOS-Apple-CarPlay-y-Localizacion).
- **Auditores de Legalidad, Seguridad y QA:** acude a [03 — Radar Intelligence y Señalización DGT](03-Radar-Intelligence-y-Senalizacion-DGT), [10 — Privacidad, RGPD, Seguridad y Marco Legal](10-Privacidad-RGPD-Seguridad-y-Marco-Legal) y [11 — Pruebas, Calidad y Métricas](11-Pruebas-Calidad-y-Metricas).
