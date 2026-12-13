# Pruebas, Calidad y Métricas

> **Navegación Wiki:** [Inicio](Home) · [Privacidad, RGPD, Seguridad y Marco Legal](10-Privacidad-RGPD-Seguridad-y-Marco-Legal) · **Pruebas, Calidad y Métricas** · [Roadmap, Costes, Despliegue y Publicación](12-Roadmap-Costes-Despliegue-y-Publicacion)

La estrategia de aseguramiento de calidad de **ROADGUARD GPS** (`docs/11_plan_pruebas.md`) combina validación automatizada determinista previa con criterios cuantitativos exigentes para pruebas de campo controladas.

---

## 1. Estrategia Piramidal de QA

```mermaid
flowchart TD
    L6["6. Pruebas de Campo Controladas (Copiloto / Vehículo Instrumentado)"]
    L5["5. Rendimiento, Batería, RAM y Estabilidad Térmica (2h-4h)"]
    L4["4. UI, Accesibilidad y Android Auto / CarPlay"]
    L3["3. Contrato OpenAPI 3.1, Feeds DGT NAP / AEMET / OSM y Seguridad API"]
    L2["2. Integración y Corredores Sintéticos (GNSS + Map-Matching + Audio + Offline)"]
    L1["1. Pruebas Unitarias (Geodesia, Límites, Márgenes, PREDICT, ROAD AI, OBD-II, Watchdog)"]

    L1 --> L2 --> L3 --> L4 --> L5 --> L6
```

| Nivel | Alcance técnico | Stack / Herramientas | Criterio de bloqueo |
| :--- | :--- | :--- | :--- |
| **1. Unitarias** | Haversine, rumbo, proyección en polilínea, curvatura de Menger, jerarquía de límites, márgenes `0/3/5/10/15`, deduplicación, *Trust Engine*, `ROAD AI`, OBD-II solo lectura y monitor `:watchdog`. | Python `unittest`, JUnit 5 (Android), XCTest (iOS), Node `node --test`. | **100 % pass** en cada commit/PR en CI. |
| **2. Integración y Corredores Sintéticos** | Trazas controladas `SYNTH-*` (paralelas, sentido contrario, límites `UNKNOWN`, distancia `AUTO`), fusión multi-fuente, A* gálibo/ZBE, cola offline `SHA-256`, SSE por `bbox`. | Python `unittest` contra servidor HTTP real en `127.0.0.1` + SQLite `:memory:`/temporal. | **0 regresiones** y `FPR = 0` en escenarios de estrés sintético. |
| **3. Contrato y Feeds** | Validación sintáctica/estructural de `docs/api/openapi.yaml` (`25` paths, `47` esquemas), parsers DATEX II v3.7, AEMET CAP v1.2, Overpass `ES:*`, auth PBKDF2/JWT y RGPD. | `PyYAML`, suites `tests/test_*.py` y `tests/test_*.mjs`. | **0 desviaciones** e invariantes legales/seguridad intactos. |
| **4. UI, Accesibilidad y Vehículo** | Bloqueo táctil `> 10 km/h`, paridad de vistas del prototipo, contraste, localización `es`/`en` (+ base `ca`/`eu`/`gl`), Android Auto `NavigationTemplate` (`DHU`) y CarPlay `CPMapTemplate`. | Node DOM contract tests, Android Studio / `DHU`, Xcode CarPlay Simulator. | **0 errores críticos** ni distracción al volante. |
| **5. Rendimiento, Batería y Térmica** | Consumo `%/h`, RAM (`PSS`/`phys_footprint`), fugas `MB/h`, *thermal throttling* con `ROAD AI` y estabilidad Doze Mode en sesiones de 2–4 h. | Android Profiler / `batterystats` / `dumpsys meminfo`, Xcode Instruments. | Cumplimiento estricto de umbrales objetivo pre-release. |
| **6. Campo Controlado** | Validación en carretera real con **conductor + copiloto operador** y receptor GNSS de referencia ($\ge 5\text{–}10\text{ Hz}$ / RTK). | Vehículo instrumentado y campaña España (autovía, urbano/túneles, convencional). | Superación de KPIs de campo y firma Go/No-Go. |

---

## 2. Inventario Exacto de Pruebas Verificadas en Repositorio y CI

Todas las suites implementadas en el repositorio se ejecutan de forma automatizada en local y en el workflow `.github/workflows/roadguard-ci.yml` (**Run `#1` con los 3 jobs en verde**):

| Suite / Módulo | Tecnología y comando | Resultado verificado | Qué valida exactamente |
| :--- | :--- | :--- | :--- |
| **Backend REST/SSE + Motores + Corredores (`tests/test_*.py`)** | Python 3.12 `unittest`<br>`python -m unittest discover -s tests -p "test_*.py" -v` | **`29 / 29` OK** (`7.13 s` en local + CI) | `test_backend_api.py` (7): salud, separación estricta `RADAR` vs `CAMERA`, `UNKNOWN`, `Idempotency-Key` + `409`, bloqueo legal de controles policiales, geo-compliance `ES/FR/DE/CH`, rutas, offline `SHA-256`, RGPD `export`/`erase`.<br>`test_datex2_and_trust.py` (7): DATEX II v3.7, OSM `ES:*`, *Trust Engine* 7 factores + veto `V_gate`, reputación anti-spam y caducidad.<br>`test_spatial_corridors.py` (5): banco `SYNTH-01`..`SYNTH-05`.<br>`test_phases_2_to_6_backend.py` (10): ingestor AEMET CAP/Overpass, A* gálibo/ZBE, PREDICT Menger/pendiente, PBKDF2 + JWT + reuse detection, SSE `bbox`, offline `gzip`, stats sin juicios, POIs `RV-02`, fusión 5 fuentes `ROAD AI` y OBD-II HTTP `422`. |
| **Contratos Prototipo y Documentación (`tests/test_prototype_and_contracts.mjs`)** | Node.js 20 `node --test` + `node --check prototype/app.js` | **`8 / 8` OK** | Existencia y tamaño de `docs/01..16` + `docs/api/openapi.yaml`, prototipo offline sin URLs externas `http://`/`https://`, 6 perfiles, márgenes `0/3/5/10/15`, distancias `100..2000 m + Auto`, separación Cámara vs Radar, catálogo real de suscripciones, etiqueta de simulación y paridad `getElementById` entre `app.js` y `index.html`. |
| **Invariantes Transversales (`tests/test_full_roadmap_structure.mjs`)** | Node.js 20 `node --test` | **`5 / 5` OK** (total Node: **`13 / 13`**) | Cero credenciales/tokens hardcodeados en código y CI, OBD-II estrictamente solo lectura, prohibición de categorías policiales, existencia de módulos Fases 1–6 (Android, Backend, Prototipo, iOS) y localización multi-idioma (`values*` + `Localizable.xcstrings`). |
| **Android `:core-navigation`** | JUnit 5 (`./gradlew :core-navigation:test`) | **`21 / 21` OK** | `SpatialAndAlertEngineTest.kt` y `RoadGuardPhase2To6CoreTest.kt`: Haversine, rumbo, proyección, rechazo de paralelas y sentido contrario, distancias `100..2000 + AUTO`, `UNKNOWN`, márgenes `0/3/5/10/15`, `RoadGuardPredictEngine`, `TurnByTurnTracker`, `SubscriptionCatalog` / `EntitlementPolicy` (`FREE`/`PREMIUM`/`PREMIUM_PLUS`) y `Obd2ReadOnlyParser`. |
| **Android `:road-ai`** | JUnit 5 (`./gradlew :road-ai:testDebugUnitTest`) | **`12 / 12` OK** | Lógica de inferencia/postprocesado local, gobernanza térmica y salvaguardas de memoria volátil sin pesos `.tflite` propietarios. |
| **Android `:watchdog`** | JUnit 5 (`./gradlew :watchdog:testDebugUnitTest`) | **`35 / 35` OK** (total Android: **`68 / 68`** + `:app:assembleDebug` `BUILD SUCCESSFUL`) | `WatchdogEngineTest.kt`: detección de apps de ubicación simulada y análisis de seguridad/privacidad en la app auxiliar Centinela (sin permiso `INTERNET`). |
| **iOS `RoadGuardCoreTests`** | Swift `XCTest` (`swift build` + `swift test` en `macos-latest`) | **Verificado en CI (`macos-latest`)** — `6` métodos `XCTest` + verificación `swiftc -parse` sobre `ios/RoadGuardApp` | `RoadGuardCoreTests.swift`: `SpatialMath` (incl. `mengerRadiusMeters`), `AlertFilterEngine` (`ES/FR/DE/CH`), `SpeedLimitEvaluator` (`UNKNOWN` y márgenes), `RoadGuardPredictEngine` (`INFERRED`), `Obd2ReadOnlyParser` solo lectura y `SubscriptionCatalog` / `EntitlementPolicy`. |
| **Validación OpenAPI YAML** | Python `PyYAML` (`yaml.safe_load`) | **OK en CI** | Valida `docs/api/openapi.yaml` (OpenAPI `3.1.0`, `25` rutas y `47` esquemas). |

> **Observación de honestidad técnica:** la ejecución de pruebas Swift/XCTest requiere toolchain Apple (`macos-latest` en GitHub Actions o equipo macOS con Xcode), ya que en Windows no existe `swiftc`/Xcode nativo.

---

## 3. Banco de Corredores Sintéticos Controlados (`SYNTH-*`)

Todos los escenarios sintéticos incluyen metadatos explícitos `"synthetic": true` / `is_demo_reference: true` para garantizar aislamiento absoluto frente a datos reales de circulación.

### 3.1. Resultados Observados en `tests/test_spatial_corridors.py` (`SYNTH-01`..`SYNTH-05`)

- **`SYNTH-01` (Vía de servicio paralela vs tronco principal — M-30 y A-6):** los puntos situados en vía de servicio paralela (`48 m` y `60 m` lateral en M-30; `50 m` perpendicular en corredor oblicuo A-6 a `315°`) son rechazados frente al umbral lateral de `35 m`, mientras que los del tronco principal coinciden al `100 %`.
- **`SYNTH-02` (Sentido contrario y ángulos oblicuos):** rechazo estricto ante $\Delta\theta = 180^\circ$, desviación oblicua de `50°` ($> 45^\circ$) y elementos rebasados (`allow_behind=False`), aceptando elementos alineados (`5°`) u omnidireccionales.
- **`SYNTH-03` (`SpeedLimitKind.UNKNOWN` y márgenes `{0, 3, 5, 10, 15}` km/h):** incluso cuando se inyecta un número espurio con tipo `UNKNOWN`, `evaluate_speed_limit` devuelve `status="UNKNOWN"`, `limit_kmh=None`, `effective_threshold_kmh=None` e `is_overspeed=False`. En límites `GENERAL`/`SPECIFIC`/`TEMPORARY`/`VARIABLE`, el umbral exacto `limit + margin` no dispara exceso hasta superarlo y rechaza márgenes no permitidos (p. ej. `7 km/h`).
- **`SYNTH-04` (Distancia automática dependiente de velocidad):** `auto_alert_distance_meters` escala de forma monótona entre topes `[200 m, 1200 m]`: `330 m` a `30 km/h`, `450 m` a `50 km/h`, `690 m` a `90 km/h` y `870 m` a `120 km/h`.
- **`SYNTH-05` (Banco sintético etiquetado de métricas de clasificación):**

```text
[SYNTHETIC CORRIDOR METRICS SYNTH-05] TP=4 FP=0 FN=0 TN=6 | Recall=1.0000 MissRate=0.0000 FPR=0.0000
```

### 3.2. Matriz Completa de Diseño Sintético (`docs/11_plan_pruebas.md`)

Los corredores `SYNTH-01` a `SYNTH-10` definidos en el plan de diseño amplían la cobertura hacia pruebas integradas de cañón urbano con HDOP oscilante (`3.5–7.5` y deriva `±18 m`), pérdida total GNSS en túnel de `1.400 m` durante `55 s`, cruces en puente a distinto nivel, precedencia normativa completa (Temporal/Variable > Específico > Regla general > `UNKNOWN`), histéresis en frontera de margen (`124..126 km/h`), deduplicación multi-fuente DGT+OSM+Comunidad, ventana de *cooldown* y apagón de red de 20 minutos con sincronización idempotente de *outbox*.

---

## 4. Métricas Cuantitativas Objetivo, Fórmulas y Criterios Go / No-Go

| Métrica | Fórmula Matemática | Objetivo Sintético | Objetivo Campo Real |
| :--- | :--- | :--- | :--- |
| **Tasa de detección (`Recall`)** | $\text{Recall} = \frac{TP}{TP + FN} \times 100\%$ | $\ge 99{,}5\%$ (fijos/tramo)<br>$\ge 97{,}0\%$ (complejos) | $\ge 99{,}0\%$ (fijos/tramo)<br>$\ge 95{,}0\%$ (urbano denso) |
| **Tasa de omisión (`Miss Rate`)** | $\text{Miss Rate} = \frac{FN}{TP + FN} = 1 - \text{Recall}$ | $\le 0{,}5\%$ ($0\%$ autopista/túnel) | $\le 1{,}0\%$ ($0\%$ autopista) |
| **Falsos positivos por distancia ($\text{FPR}_{100\text{km}}$)** | $\text{FPR}_{100\text{km}} = \frac{FP}{D_{\text{total}}[\text{km}]} \times 100$ | $\le 0{,}2\text{ FP} / 100\text{ km}$ | $\le 0{,}5\text{ FP} / 100\text{ km}$ |
| **Tasa en segmentos negativos de estrés ($\text{FDR}$, $\text{FPR}_{\text{neg}}$)** | $\text{FDR} = \frac{FP}{TP + FP} \quad ; \quad \text{FPR}_{\text{neg}} = \frac{FP}{FP + TN_{\text{cand}}}$ | $\text{FPR}_{\text{neg}} \le 0{,}5\%$ | $\text{FDR} \le 2{,}0\%$<br>$\text{FPR}_{\text{neg}} \le 1{,}0\%$ |
| **Antelación real en metros ($d_{\text{ant}}$)** | $d_{\text{ant}} = s_{\text{ruta}}(P_{\text{evento}}) - s_{\text{ruta}}(P_{\text{alerta\_inicio}})$ | $\lvert d_{\text{ant}} - d_{\text{cfg}} \rvert \le 20\text{ m}$ | $[d_{\text{cfg}} - 35\text{ m},\, d_{\text{cfg}} + 25\text{ m}]$ a $120\text{ km/h}$ |
| **Antelación real en segundos ($t_{\text{ant}}$)** | $t_{\text{ant}} = \frac{d_{\text{ant}}}{v_{\text{vehículo}}}$ | Modo Auto: $15\text{–}25\text{ s}$ | Modo Auto: $\ge 15\text{ s}$ (mín. $\ge 8\text{ s}$ en $100\text{ m}$ urbano) |
| **Latencia punta-a-punta ($L_{\text{E2E}}$)** | $L_{\text{E2E}} = t_{\text{render\_UI/audio}} - t_{\text{fix\_GNSS\_cruce\_umbral}}$ | $\text{p50} \le 120\text{ ms}$<br>$\text{p95} \le 220\text{ ms}$ | $\text{p95} \le 250\text{ ms}$ (local/UI)<br>$\text{p99} \le 350\text{ ms}$ (bus BT) |
| **Consumo de batería ($\Delta B$)** | $\Delta B = \frac{\text{SoC}(t_0) - \text{SoC}(t_1)}{(t_1 - t_0)_{\text{horas}}}$ | N/A (emulador no válido) | $\le 5\%/\text{h}$ pantalla apagada<br>$\le 9\%/\text{h}$ mapa activo<br>$\le 14\%/\text{h}$ con ROAD AI |
| **Consumo de RAM y fugas ($M_{\text{PSS}}, \text{Leak}$)** | $\text{Leak} = \frac{\text{PSS}(t_{\text{fin}}) - \text{PSS}(t_{\text{estab}})}{\Delta t_{\text{horas}}}$ | $\text{PSS}_{\text{base}} \le 180\text{ MB}$<br>$\text{Leak} \le 1\text{ MB/h}$ | $\text{PSS}_{\text{base}} \le 180\text{ MB}$<br>$\text{PSS}_{\text{AI}} \le 380\text{ MB}$<br>$\text{Leak} \le 2\text{ MB/h}$ |
| **Precisión geográfica ($\text{CEP50} / \text{CEP95}$)** | $\text{CEP}_p = \text{Percentil}_p\left(\{\|\hat{x}_i - x_i^{\text{ref}}\|_2\}_{i=1}^N\right)$ | Cielo abierto:<br>$\text{CEP50} \le 2{,}0\text{ m}$<br>$\text{CEP95} \le 4{,}5\text{ m}$ | Cielo abierto: $\le 2{,}5 / 6{,}0\text{ m}$<br>Urbano denso: $\le 5{,}0 / 12{,}0\text{ m}$ |

### Criterios Automáticos de Bloqueo de Release (*Go / No-Go*)

Una versión candidata pasa a **NO-GO** si presenta cualquier fallo de seguridad vial o geo-legal, cualquier regresión en corredores sintéticos `SYNTH-*`, $\text{Miss Rate} > 1{,}0\%$, $\text{FPR}_{100\text{km}} > 0{,}5$ o $\text{FPR}_{\text{neg}} > 1{,}0\%$, cualquier *crash* o cierre del `ForegroundService` por el SO, fugas $> 2\text{ MB/h}$, rotura del contrato OpenAPI o transmisión no autorizada de coordenadas precisas o fotogramas.

---

## 5. Protocolo de Pruebas de Campo Controladas (Copiloto Obligatorio)

Ninguna validación en vía pública puede poner en riesgo al conductor ni vulnerar el **artículo 18 del RGC**:

1. **Separación estricta de roles:** el **conductor** únicamente conduce respetando íntegramente las normas y límites físicos de la vía, con **prohibición absoluta de tocar o configurar el dispositivo**; el **copiloto/operador de QA** viaja en el asiento del acompañante gestionando el equipo secundario de anotación, tiempos, temperatura y diagnóstico.
2. **Soporte homologado y trayectorias de referencia:** montaje sin obstruir el campo de visión ni airbags; medición de `CEP50/CEP95` frente a receptor GNSS de referencia ($\ge 5\text{–}10\text{ Hz}$ / RTK).
3. **Respeto estricto de los límites de velocidad:** los avisos de exceso se validan en corredores sintéticos, en pistas cerradas o mediante márgenes de prueba (`0` o `3 km/h`) en tramos adecuados sin rebasar los límites legales en vía pública.
4. **Campaña mínima pre-release en España (240 km):**
   - `120 km` en autovía/autopista con vías de servicio paralelas, radares fijos/tramo y proyección Android Auto / CarPlay.
   - `40 km` en entorno urbano denso y túneles con audio Bluetooth HFP/A2DP y pantalla apagada.
   - `80 km` en carretera convencional y secundaria (cambios frecuentes `90/70/50`, tramos `UNKNOWN`, pérdida de cobertura y modo offline).

> **Estado actual frente a campo real:** los tests unitarios, de integración HTTP y de corredores sintéticos están verificados al 100 %, pero **la campaña de conducción real en carretera sigue pendiente** (incluyendo validación acústica TTS en marcha, comportamiento real de rumbo/zoom por velocidad, estabilidad térmica y batería en trayectos largos).
