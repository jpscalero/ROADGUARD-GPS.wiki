# 09 · UX/UI, Prototipo Offline y Personalización

> **Fuentes en el repositorio:** [`docs/08_diseno_ux_ui.md`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/08_diseno_ux_ui.md) · [`docs/09_prototipo_pantallas.md`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/docs/09_prototipo_pantallas.md) · [`prototype/README.md`](https://github.com/jpscalero/ROADGUARD-GPS/blob/main/prototype/README.md) · [`android/app/src/main/java/com/roadguard/gps/ui/`](https://github.com/jpscalero/ROADGUARD-GPS/tree/main/android/app/src/main/java/com/roadguard/gps/ui)

---

## 1. Sistema Visual «Copiloto Técnico de Precisión»

**ROADGUARD GPS** adopta una identidad propia sobria y técnica orientada a la seguridad jurídica y vial en España, sin gamificación distractora ni copia de terceros (*trade dress* limpio):

- **Regla del vistazo de 1,5 s:** En conducción activa, el HUD muestra un máximo de **3 bloques activos** (maniobra siguiente, velocímetro + disco límite `R-301`, y hasta **2 tarjetas de alerta simultáneas**).
- **Transparencia epistémica:** Todo elemento distingue visualmente **`Confirmado`** (fuente oficial DGT/SCT/DT-GV o cartografía validada), **`Pendiente`** (reporte comunitario en validación), **`Inferido`** (*ROADGUARD PREDICT* / *ROAD AI*) y **`Límite desconocido`** (`--` cuando falta dato fiable).

### 1.1 Paletas de Color y Tokens Verificados

| Modo / Token | Fondo Canvas | Superficie 1 | Texto Primario | Acento Principal | Contraste WCAG |
|---|---|---|---|---|---|
| **Modo Oscuro («Noche Asfalto» — defecto)** | `#0B0F14` | `#131922` (`#1B2330` en botones) | `#F4F7FB` | `#22D3EE` (Cian telemetría) | **17,89:1** texto s/ canvas · **10,63:1** cian s/ canvas (AAA) |
| **Modo Claro Alto Contraste («Día Solar»)** | `#F4F6F9` | `#FFFFFF` (borde `#64748B` / `#CBD5E1`) | `#0B111A` | `#0369A1` (Azul vial) | **18,93:1** texto s/ surface-1 · **5,93:1** azul s/ surface-1 (AA+/AAA) |
| **Perfil Nocturno Atenuado (`NIGHT`)** | `#070A0E` | `#10151D` | `#F4F7FB` | `#38BDF8` | Preserva adaptación escotópica sin deslumbrar en parabrisas |
| **Paleta Daltónica Alternativa** | — | — | — | Azul `#38BDF8` / Ámbar `#F59E0B` / Magenta `#E879F9` | Redundancia obligatoria: **color + geometría + pictograma + texto** |

Tokens semánticos de confianza:
- **Confirmado:** `#34D399` (oscuro) / `#047857` (claro).
- **Pendiente:** `#FBBF24` (oscuro) / `#B45309` (claro).
- **Inferido:** `#C4B5FD` (oscuro) / `#6D28D9` (claro).
- **Límite desconocido:** `#94A3B8` (oscuro) / `#475569` (claro) con disco de borde discontinuo `--`.
- **Peligro crítico Nivel 1:** fondo `#B91C1C` (`#FFFFFF` s/ `#B91C1C` = `6,47:1`) y texto `#FF6B6B` / `#FF8585` (`7,52:1` s/ `#131922`).

### 1.2 Tipografía, Ergonomía Táctil y Accesibilidad

- **Cifras tabulares obligatorias (`fontFeatureSettings = "tnum"` / `tabular-nums`):** Velocímetro (`52sp`), cifra del disco `R-301` (`28sp–30sp`), distancia a maniobra (`32sp–34sp`) y distancias de alerta (`22sp`), evitando vibración horizontal al cambiar dígitos. Tamaño mínimo absoluto en HUD activo: **`14sp`**.
- **Tamaños mínimos táctiles:**
  - En parado / configuración: `>= 48dp × 48dp`.
  - Controles auxiliares de mapa en conducción (recentrado `RoadGuardMapView`, zoom, brújula): **`>= 56dp × 56dp`**.
  - Botones primarios de respuesta rápida en HUD (Reportar peligro, Silenciar voz, Sigue ahí / Ya no está, Iniciar conducción): **`>= 64dp × 64dp`** (separación mínima `12–16dp`).
- **TalkBack / VoiceOver y Multisensorialidad:** Agrupación semántica del velocímetro con `LiveRegionMode.Polite` únicamente en cambios relevantes de tramo o alerta (nunca anuncios por cada metro GPS), descripciones viales naturales en español de España, audio `es-ES` con *ducking* multimedia y patrones hápticos diferenciados por prioridad.

---

## 2. Catálogo Visual DGT, Jerarquía de Alertas y Modo Coche

### 2.1 Diferenciación Estricta Radar vs. Cámara CCTV y Señales DGT

| Elemento | Código / Categoría | Geometría y Vector Drawable (`res/drawable/`) | Regla visual obligatoria |
|---|---|---|---|
| **STOP** | `R-2` (`SignCategory.STOP`) | `ic_sign_stop_r2.xml` — Octógono rojo `#DC2626`, borde blanco, letras vectoriales `STOP` | Prioridad Nivel 1 ante aproximación sin deceleración |
| **Ceda el paso** | `R-1` (`SignCategory.GIVE_WAY`) | `ic_sign_yield_r1.xml` — Triángulo invertido blanco con aro rojo | Glorietas, enlaces e incorporaciones |
| **Paso de peatones** | `S-13` / `P-20` (`PEDESTRIAN_CROSSING`) | `ic_sign_pedestrian.xml` — Cuadrado azul `S-13` con triángulo blanco y peatón | Prioridad elevada en perfil `Urbano` |
| **Semáforo** | `P-3` (`TRAFFIC_LIGHT`) | `ic_sign_traffic_light.xml` — Triángulo peligro con luces roja/ámbar/verde | Travesías e intersecciones reguladas |
| **Velocidad máxima / Desconocido** | `R-301` (`SPEED_LIMIT`) | Disco blanco con aro rojo (`SpeedLimitSignBadge`) o **aro gris discontinuo `--`** si `SpeedLimitKind.UNKNOWN` | Prohibido inventar límites (`RV-01`); variantes para `TEMPORARY` (fondo amarillo obras) y `VARIABLE` |
| **Peligro / Curva / ZBE / ROAD AI** | `P-*` / `P-13a` / `R-120` | `ic_sign_danger.xml`, `ic_sign_curve.xml`, `ic_sign_zbe.xml`, `ic_road_ai.xml` | Identificación unívoca de riesgo vial, ZBE y visor óptico local |
| **Radar de velocidad** | `EnforcementCategory.RADAR` | `ic_radar_fixed.xml` — Escudo rojo con cinemómetro y ondas Doppler/láser | Aviso cinemómetro con límite y barra media en radar de tramo |
| **Cámara de tráfico (NO radar)** | `EnforcementCategory.CAMERA` | `ic_camera_cctv.xml` — **Hexágono cian CCTV sin ondas ni cifra de velocidad** | Etiqueta obligatoria **`CÁMARA DE TRÁFICO · NO MIDE VELOCIDAD`** para evitar frenazos injustificados |

### 2.2 Jerarquía de Alertas en 4 Niveles y Plataformas Vehiculares

1. **Nivel 1 (`CRITICAL_NAV_HAZARD`):** Peligros inmediatos en calzada, `STOP R-2` inminente, foto-rojo, giro `< 150 m` o exceso sostenido sobre margen. Interrumpe locución inferior.
2. **Nivel 2 (`RELEVANT_SIGN`):** Pasos de peatones `S-13/P-20`, semáforos `P-3`, glorietas `R-1`, descensos bruscos de límite y avisos ZBE.
3. **Nivel 3 (`RADAR_AND_SPEED`):** Radares fijos, de tramo y transiciones `R-301` / entrada en tramo `UNKNOWN`.
4. **Nivel 4 (`SECONDARY_INFO`):** Cámaras CCTV de tráfico, predicciones `ROADGUARD PREDICT` (`INFERRED`) y contexto pasivo (silenciado en voz por defecto durante marcha).

**Android Auto y Apple CarPlay:** Respetan plantillas cerradas del sistema (`NavigationTemplate`, `RoutePreviewNavigationTemplate`, `PlaceListNavigationTemplate`, `Alert` con máx. 4 botones en `ActionStrip` y pantallas de ajustes marcadas `Parking-only` en Android Auto; `CPMapTemplate`, `CPNavigationSession`, `CPManeuver` y `CPNavigationAlert` en CarPlay con `CarPlaySceneDelegate.swift`).

---

## 3. Las 18 Pantallas (Parte 17.2) y Bloqueo en Conducción

| ID | Pantalla | Función principal | Comportamiento en marcha |
|---|---|---|---|
| `P-01` | **Inicio** | Arranque rápido 1-toque, vehículo/ZBE, perfil activo, conectividad y permisos | Acceso simplificado; sin listas extensas |
| `P-02` | **Navegación HUD** | Mapa MapLibre/Vectorial, maniobra, velocímetro + `R-301`/`--`, hasta 2 alertas y controles `>= 64dp` | **Superficie activa principal** |
| `P-03` | **Búsqueda** | Dirección, coordenadas o POI por voz/texto e índice offline | Teclado bloqueado en movimiento; prioridad voz |
| `P-04` | **Rutas con comparador** | Comparativa de hasta 3 rutas (distancia, duración, peajes, tráfico, obras, consumo est., giros/carriles, ZBE) | Edición bloqueada; selección rápida previa |
| `P-05` | **Radares** | Diferenciación Radar fijo / Tramo / Foto-rojo / Móvil `Pendiente` / Cámara CCTV | Solo consulta de corredor próximo |
| `P-06` | **Señalización** | *Traffic Sign Intelligence* + *ROADGUARD PREDICT* (`INFERRED`) + *ROAD AI* local | Lectura sin interacción compleja |
| `P-07` | **Peligros** | Obras, accidente, vehículo detenido, niebla, hielo (DGT V-16 / SRTI / comunidad) | Reporte rápido 1-toque o voz |
| `P-08` | **Comunidad** | Consenso colaborativo `Sigue ahí` / `Ya no está` (sin controles policiales de alcohol/drogas) | Formulario manual **bloqueado**; solo validación rápida |
| `P-09` | **Estadísticas** | *Road Stats* descriptivo local por tipo de vía (sin juicios de conducción segura/insegura) | **Bloqueada en conducción** |
| `P-10` | **Historial** | Trayectos temporales bajo consentimiento RGPD y exportación/borrado inmediato | **Bloqueada en conducción** |
| `P-11` | **Favoritos** | Casa, Trabajo, lugares frecuentes y recientes sujetos a consentimiento | Creación/borrado **bloqueados** |
| `P-12` | **Mapas offline** | Paquetes por CC.AA./Provincia con verificación criptográfica **`SHA-256`** | Gestión **bloqueada en conducción** |
| `P-13` | **Vehículos** | Perfiles (turismo, moto, furgoneta, camión, bicicleta), gálibo, peso y distintivo ZBE (`ZERO/ECO/C/B/NONE`) | **Bloqueada en conducción** |
| `P-14` | **Configuración** | Perfiles, distancias `100..2000 m + Auto`, márgenes `0/3/5/10/15`, categorías, audio Bluetooth y tema | **Bloqueada en conducción** (solo voz mute en HUD) |
| `P-15` | **Privacidad** | Sin grabación continua ni historial permanente por defecto; exportación JSON y borrado local RGPD | **Bloqueada en conducción** |
| `P-16` | **Cuenta** | Uso anónimo local por defecto; sincronización autenticada JWT opcional | **Bloqueada en conducción** |
| `P-17` | **Suscripciones** | Planes `Gratis (FREE)`, `Premium` y `Premium Plus` (seguridad vial esencial 100 % gratuita y sin anuncios) | **Bloqueada en conducción** |
| `P-18` | **Ayuda** | Leyenda DGT, diferenciación Radar vs. Cámara, art. 18 RGC y diagnóstico de sensores | **Bloqueada en conducción** |

### Regla de Bloqueo en Conducción (Art. 18 RGC)
- En las aplicaciones nativas Android (`MainActivity.kt`, `HomeScreen.kt`, `NavigationScreen.kt`, `SettingsScreen.kt`, `PrivacyScreen.kt`, `SearchAndRoutesScreen.kt`, `CommunityHazardsScreen.kt`, `ServicesStatsOfflineScreen.kt`) e iOS (`AppViewModel.swift`), al superar **`10 km/h`** (`currentSpeedKmh > 10`) se bloquean automáticamente la navegación a pantallas de configuración/gestión, la edición de preferencias, la búsqueda por teclado, los formularios comunitarios y la gestión de vehículos, mostrando el aviso `Edición bloqueada en conducción (> 10 km/h) · Art. 18 RGC` con retorno directo al HUD.
- En el prototipo web de demostración (`prototype/app.js`), el umbral preventivo se activa ya desde **`> 5 km/h`** para facilitar las pruebas interactivas del evaluador.

**Estados especiales obligatorios:**
- **Vacío:** Mensajes claros con acción única en parado.
- **Límite desconocido (`UNKNOWN`):** Disco discontinuo `--`; nunca emite falsos avisos de exceso ni inventa límites (`RV-01`).
- **Modo Offline:** Mantiene mapa, guiado local, límites cacheados y radares fijos con indicador de ausencia de reportes en tiempo real.
- **Degradación GPS / Túnel:** Indicación de señal GPS perdida o estimación marcada como `Inferido` (con apoyo de velocidad CAN si hay OBD-II solo lectura).

---

## 4. Perfiles de Vía y Personalización Granular

| Perfil (`RoadProfile`) | Escenario | Distancia por defecto | Margen inicial | Comportamiento destacado |
|---|---|---|---|---|
| **Urbano (`URBAN`)** | Calles 20/30/50 y ZBE | `250 m` (o `Auto`) | `+5 km/h` | Prioriza `S-13` peatones, `P-3`, foto-rojo, `R-2` STOP y ZBE |
| **Convencional (`CONVENTIONAL`)** | Nacionales/secundarias (`90`) | `500 m` (o `Auto`) | `+5 km/h` | Refuerza curvas `P-13`, cruces `STOP`/`Ceda`, peligros y travesías `50` |
| **Autovía (`DUAL_CARRIAGEWAY`)** | Vías rápidas (`100/120`) | `1000 m` | `+5 km/h` | Anticipación media-larga en incorporaciones y radares fijos/tramo |
| **Autopista (`MOTORWAY`)** | Autopistas y gran recorrido | `1500 m` | `+10 km/h` | Anticipación extendida para tramos largos, peajes y áreas de servicio |
| **Nocturno (`NIGHT`)** | Conducción nocturna / túneles | `1000 m` | `+3 km/h` | Fuerza Modo Oscuro atenuado (`#070A0E`) y refuerza alertas de peligro y voz |
| **Personalizado (`CUSTOM`)** | Ajuste libre del usuario | Granular / `Auto` | `0/3/5/10/15` | Se activa automáticamente al personalizar categoría, distancia o margen |

- **Distancias soportadas (`AlertFilterEngine.ALLOWED_DISTANCES_METERS`):** `100`, `150`, `250`, `300`, `500`, `750`, `1000`, `1500`, `2000 m` + **`Automático`** (calculado dinámicamente según velocidad en `m/s` × tiempo de anticipación por perfil, acotado entre `150 m` y `1200 m` en `:core-navigation` y `150–2000 m` en prototipo web).
- **Márgenes configurables (`SpeedLimitEvaluator.ALLOWED_MARGINS_KMH`):** **`0`**, **`3`**, **`5`**, **`10`** y **`15 km/h`**. El disco `R-301` muestra siempre el límite legal exacto sin alterarlo.

---

## 5. Guía del Prototipo Web Interactivo (100 % Offline)

El prototipo ejecutable (`prototype/index.html`, `prototype/styles.css`, `prototype/app.js`) no realiza peticiones a CDNs ni APIs externas y declara de forma permanente **`SIMULACIÓN DE PROTOTIPO · Datos ficticios`**.

### Cómo abrirlo
```powershell
# Opción 1: abrir prototype/index.html directamente en el navegador
# Opción 2: servidor HTTP local
python -m http.server 8090 --directory prototype
```

### Capacidades interactivas incluidas
- **12 pantallas en barra lateral + 5 módulos en modal:** `Inicio`, `Navegación HUD` (con `<canvas>` vectorial interactivo con zoom, arrastre, recentrado e inspector de hitos), `Comparador Rutas`, `Radares y Cámaras`, `Señalización + PREDICT`, `ROAD AI (Conceptual)`, `Comunidad / Reportes`, `Estadísticas`, `Vehículos y ZBE`, `Mapas Offline`, `Personalización` y `Privacidad`, además de los modales `Ayuda DGT (P-18)`, `Historial (P-10)`, `Suscripciones (P-17)`, `Cuenta (P-16)` y `Vista previa Android Auto / CarPlay (Limitaciones)`.
- **Controles en vivo:** Cambio instantáneo `Modo Oscuro` / `Modo Claro Alto Contraste`, paleta daltónica, selector de los 6 perfiles, `Modo Offline`, selector demostrativo de idioma (`es-ES` / `en` / `ca` / `eu` / `gl`), locución opcional Web Speech API (`es-ES`), panel **OBD-II · Solo lectura (Modo Demo)** (`RPM`, temperatura motor, voltaje 12V, consumo estimado sin escritura CAN) y botón de parada inmediata (`Detener vehículo 0 km/h`) cuando el bloqueo art. 18 RGC está activo.

### Simulador de Ruta Paso a Paso (10 Hitos)

| Hito | Vía simulada | Evento / Señal DGT demostrada | Confianza / Regla verificada |
|---|---|---|---|
| **1. Inicio Urbano** | Calle Mayor (`30 km/h`) | Acceso a ZBE Distrito Centro | `Confirmado` |
| **2. Peatones** | Calle Mayor · Tramo escolar | Paso de peatones `S-13 / P-20` | `Confirmado` · Nivel 2 |
| **3. Semáforo + Foto-rojo** | Av. Reyes Católicos (`50 km/h`) | Semáforo `P-3` + Radar de semáforo | `Confirmado` · Nivel 1 + 2 |
| **4. STOP R-2** | C/ Princesa → Enlace | Señal octogonal `STOP R-2` | `Confirmado` · Nivel 1 crítico |
| **5. Glorieta Ceda** | Glorieta Puerta de Hierro (`40 km/h`) | `Ceda el paso R-1` · 2.ª salida | `Confirmado` · Nivel 2 |
| **6. Cámara DGT** | Enlace M-30 Norte (`80 km/h`) | Hexágono cian CCTV (`NO mide velocidad`) | `Confirmado` · Nivel 4 (diferenciación estricta) |
| **7. Límite `--`** | Ramal secundario sin señalizar | Disco gris discontinuo `--` | `Límite desconocido` · Prohibido inventar cifra (`RV-01`) |
| **8. PREDICT** | Autovía A-6 km 9,5 (`120 km/h`) | Retención habitual en incorporación (`82%`) | `Inferido` (*ROADGUARD PREDICT*) |
| **9. Radar Fijo** | Autovía A-6 km 11,8 (`120 km/h`) | Velocidad simulada `126 km/h` frente a radar fijo | Prueba dinámica de márgenes `0 / 3 / 5 / 10 / 15 km/h` |
| **10. Tramo + Peligro** | Túnel A-6 (`100 km/h`) | Radar de tramo (`97 / 100 km/h`) + vehículo detenido | `Confirmado` (tramo) + `Pendiente` (consenso `Sigue ahí` / `Ya no está`) |
