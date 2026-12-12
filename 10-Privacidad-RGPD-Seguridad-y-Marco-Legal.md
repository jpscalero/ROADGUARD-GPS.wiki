# Privacidad, RGPD, Seguridad y Marco Legal

> **Navegación Wiki:** [Inicio](Home) · **Privacidad, RGPD, Seguridad y Marco Legal** · [Pruebas, Calidad y Métricas](11-Pruebas-Calidad-y-Metricas) · [Roadmap, Costes, Despliegue y Publicación](12-Roadmap-Costes-Despliegue-y-Publicacion)

**ROADGUARD GPS — Ultimate Edition 2.0** está diseñado bajo dos pilares no negociables: **cumplimiento normativo estricto en España y la Unión Europea** y **privacidad desde el diseño y por defecto (*Edge-First / Zero-Tracking*)**.

> **Nota institucional y de trazabilidad:** Este análisis técnico-jurídico consolida las especificaciones de `docs/14_riesgos_legales.md`, `docs/15_estrategia_privacidad.md`, `SECURITY.md` y `THIRD_PARTY_NOTICES.md`, junto con los controles ya implementados en código. Antes de la publicación comercial definitiva en tiendas, los textos legales finales y la EIPD deben refrendarse por asesoría jurídica colegiada y el Delegado de Protección de Datos (DPD/DPO).

---

## 1. Marco Legal Vial en España y Europa

### 1.1. Distinción Estricta bajo el Art. 13.6 LTSV (España)

La legalidad de las herramientas de asistencia al conductor en España se rige por el **artículo 13.6 del Texto Refundido de la Ley sobre Tráfico, Circulación de Vehículos a Motor y Seguridad Vial** (Real Decreto Legislativo 6/2015) y su régimen sancionador (arts. 76, 77.h y 80 LTSV):

| Categoría | Naturaleza técnica | Situación legal en España | Sanción aplicable | Posición en ROADGUARD GPS |
| :--- | :--- | :--- | :--- | :--- |
| **Avisador GPS** | Consulta bases de datos públicas o autorizadas de coordenadas (DGT NAP, SCT, DT-GV, OpenStreetMap) y las compara con la posición GNSS del usuario. | **100 % LEGAL** (exclusión expresa del art. 13.6 LTSV *in fine*). | Sin sanción. | **Única categoría implementada.** |
| **Detector de radar** | Hardware o mecanismo pasivo/activo que capta emisiones electromagnéticas (bandas K, Ka, Multaradar) o láser de cinemómetros. | **PROHIBIDO** (basta llevarlo en el vehículo, incluso apagado). | Infracción grave: **200 € y 3 puntos**. | **Prohibido por arquitectura.** Cero integración RF/láser y `ROAD AI` restringido a señales viales y peligros objetivos. |
| **Inhibidor de radar** | Dispositivo que emite señales o interfiere para anular, cegar o falsear la medición del cinemómetro. | **TERMINANTEMENTE PROHIBIDO**. | Infracción muy grave: **6.000 € y 6 puntos** (conductor/titular) y hasta **30.000 €** (taller instalador). | **Incompatible e inaceptable.** Prohibido cualquier mecanismo de evasión o interferencia. |

**Invariantes de blindaje normativo:**
1. **`ROAD AI` acotado:** la visión artificial local solo reconoce señalización vertical estándar, límites de velocidad y peligros objetivos en calzada; está prohibido entrenarla o usarla para detectar vehículos policiales camuflados o trípodes.
2. **Separación estricta de vigilancia:** el modelo de datos (`backend/roadguard_api/models.py`) y la UI distinguen taxativamente `RADAR`, `CAMERA` (cámaras de tráfico/cinturón/OCR que **no** inventan límites ni simulan radares de velocidad) y `CONTROL` (ZBE / gálibo).
3. **Neutralidad de propósito:** las alertas informan para prevenir excesos involuntarios y mejorar la seguridad vial, nunca para eludir la acción de los agentes.

### 1.2. Prohibición de Controles Policiales (Art. 36.23 LO 4/2015)

La difusión sistemática de la ubicación exacta o imágenes de controles preventivos de alcoholemia, drogas o seguridad ciudadana puede vulnerar el **artículo 36.23 de la Ley Orgánica 4/2015 de Protección de la Seguridad Ciudadana**, tipificado como infracción grave (**601 € a 30.000 €**) por el riesgo sobre el éxito de los operativos y la seguridad de los agentes.

Para eliminar este riesgo legal y de seguridad vial:
- El backend bloquea explícitamente las categorías prohibidas (`FORBIDDEN_REPORT_CATEGORIES` en `backend/roadguard_api/models.py`):
  - `ALCOHOL_CHECKPOINT`
  - `DRUG_CHECKPOINT`
  - `POLICE_CONTROL`
- Cualquier petición `POST /v1/reports` con esas categorías recibe un **rechazo legal HTTP explícito**, verificado en las pruebas automatizadas (`test_backend_api.py` y `test_full_roadmap_structure.mjs`).
- La taxonomía comunitaria permitida se limita a peligros viales objetivos (`ACCIDENT`, `ROADWORK`, `CONGESTION`, `OBSTACLE`, `SIGN_DISCREPANCY`, `WEATHER_HAZARD`) y vigilancia genérica de velocidad (`MOBILE_RADAR`) donde la ley nacional lo permite.
- No se permite capturar ni subir fotografías o vídeos desde los flujos en conducción.

### 1.3. Ergonomía y Seguridad en la Interacción (Art. 18 RGC y Art. 133 RGC)

El **artículo 18 del Reglamento General de Circulación (RD 1428/2003)** prohíbe al conductor sujetar el teléfono con la mano (**200 € y 6 puntos**), manipular manualmente la pantalla del navegador/móvil en soporte durante la marcha o utilizar auriculares (**200 € y 3 puntos**).

Controles implementados y obligatorios en ROADGUARD GPS:
- **Bloqueo en movimiento (*Lockout > 10 km/h*):** al superar `10 km/h` (con histéresis de parada segura $\ge 5\text{ s}$ a `0 km/h`), se bloquean teclados virtuales, búsquedas textuales libres, edición de ajustes y formularios complejos.
- **Voz prioritaria y proyección vehicular:** síntesis TTS `es-ES` con gestión de foco de audio Bluetooth HFP/A2DP por los altavoces del vehículo y plantillas nativas anti-distracción en **Android Auto (`NavigationTemplate`)** y **Apple CarPlay (`CPMapTemplate`)**.
- **Prevalencia de la vía (art. 133 RGC) y regla anti-invención (`RV-01`):** la señalización física y las indicaciones de los agentes prevalecen siempre. Cuando no consta un límite verificable ni regla general inequívoca, el sistema clasifica el tramo como `SpeedLimitKind.UNKNOWN` y muestra `--` / `Límite desconocido`, **sin inventar jamás un número** ni emitir falsos avisos de exceso.

### 1.4. Motor Geo-Compliance Transfronterizo (`ES`, `FR`, `DE`, `CH`)

El backend (`_apply_geo_compliance` en `backend/roadguard_api/storage.py`) y los núcleos móviles (`AlertFilterEngine` en Kotlin y Swift) adaptan automáticamente el comportamiento al país detectado:

| Código | Jurisdicción | Marco jurídico y sanción | Modo aplicado en ROADGUARD GPS |
| :--- | :--- | :--- | :--- |
| **`ES`** | España | Art. 13.6 LTSV + LO 4/2015 art. 36.23. | `ES_AVISADOR_LEGAL`: avisador legal completo con fuentes públicas/autorizadas y peligros viales; sin controles de alcohol/drogas ni policiales. |
| **`FR`** | Francia | *Décret n° 2012-3* y *Code de la route* art. R413-15 (hasta **1.500 €**, **6 puntos** e incautación). | `FR_ZONES_DE_DANGER`: suprime el pin exacto (`exact_pin_suppressed = True`), aplica desplazamiento determinista y transforma radares en **Zones de danger** (`300 m` si $\le 50\text{ km/h}$, `2.000 m` si $\le 90\text{ km/h}$, `4.000 m` si $> 90\text{ km/h}$). |
| **`DE`** | Alemania | *StVO § 23 Abs. 1c* (**75 € y 1 punto**; prohibición también si el acompañante asiste al conductor). | `DE_DISABLED_STVO_23_1C`: desactiva las alertas de radares en tiempo real (`alerts_disabled = True`), manteniendo navegación, límites legales y peligros físicos. |
| **`CH`** | Suiza | *SVG Art. 57b y Art. 98a* (multas elevadas y **confiscación/destrucción** del dispositivo). | `CH_PURGED_SVG_57B`: bloqueo estricto y **purga local de la capa de radares** (`alerts_disabled = True`, `purged = True`) al aproximarse y entrar en territorio suizo. |

---

## 2. Propiedad Intelectual, Licencias y Atribuciones

El código fuente original de ROADGUARD GPS se distribuye bajo **Apache License 2.0** (`LICENSE`). Las fuentes externas y bibliotecas siguen las condiciones documentadas en `THIRD_PARTY_NOTICES.md`:

- **OpenStreetMap (`ODbL 1.0`):** atribución obligatoria **`© OpenStreetMap contributors`** en mapas y créditos legales. Se mantiene separación lógica (*Collective Database*) respecto a capas oficiales y propias para evitar contaminación *Share-Alike* de lógica propietaria.
- **Sector Público España/UE (Directiva 2010/40/UE, Reglamento Delegado (UE) 2022/670 y Ley 37/2007 RISP):**
  - **DGT — Punto de Acceso Nacional (`nap.dgt.es`):** mención de origen y marca temporal de actualización; prohibido sugerir aval oficial o utilizar su logotipo institucional.
  - **Servei Català de Trànsit (SCT):** mención expresa de origen y frescura del dato.
  - **Gobierno Vasco — Dirección de Tráfico (`DT-GV` / Trafikoa):** atribución obligatoria bajo licencia **`CC BY`**.
  - **AEMET OpenData (avisos CAP v1.2):** atribución obligatoria `© AEMET` conservando integridad y vigencia temporal del aviso.
- **Política *Clean-Room*:** prohibición absoluta de *scraping*, descompilación o copia de bases privadas, código o *trade dress* de terceros (Radarbot, Waze, TomTom, Coyote, Sygic o Google Maps), conforme a la Ley de Propiedad Intelectual (RDL 1/1996), Directiva 96/9/CE y Ley 3/1991 de Competencia Desleal.
- **Datos sintéticos de prueba:** los ficheros de `backend/data/` llevan marca explícita `is_demo_reference` / `synthetic` y **no** son un feed oficial en directo.

---

## 3. Privacidad desde el Diseño y Ciberseguridad (RGPD / LOPDGDD)

La arquitectura responde al **artículo 25 del RGPD**, la **LOPDGDD (LO 3/2018)**, las **Directrices 01/2020 del CEPD** sobre vehículos conectados y los criterios de la **AEPD**.

### 3.1. Principios Aplicados por Defecto

1. **Sin cuenta obligatoria y cero rastreo publicitario (`RF-066`):** el avisador GPS funciona en modo invitado sin registro, sin GAID/IDFA y sin SDKs publicitarios de terceros.
2. **Sin almacenamiento permanente de trayectos por defecto:** durante la marcha, la ventana reciente para rumbo y *dead-reckoning* reside únicamente en memoria RAM volátil y se descarta al finalizar la conducción. El historial local es estrictamente **opt-in**, cifrado y con retención configurable o borrado inmediato.
3. **`ROAD AI` volátil en RAM (`RF-057`):** en Android (`android/road-ai/`), `CameraX` (`STRATEGY_KEEP_ONLY_LATEST`) procesa fotogramas uno a uno en memoria mediante **Google LiteRT** bajo control térmico. **Cero grabación continua de vídeo por defecto** y cero subida de imágenes, matrículas o rostros a servidores.
4. **Minimización de red:** los motores espaciales se ejecutan localmente en `:core-navigation` (Android) y `RoadGuardCore` (iOS). La descarga de mapas/avisos se diseña por **paquetes regionales con verificación `SHA-256`** (`/v1/offline/regions/{id}/download`) o celdas gruesas H3/Geohash (~5–10 km) sin enviar un flujo continuo de coordenadas exactas.

### 3.2. Criptografía, Sesiones y Protección de Datos

| Capa | Diseño e Implementación en Repositorio |
| :--- | :--- |
| **Autenticación y Contraseñas (`auth.py`)** | Hashing con **PBKDF2-HMAC-SHA256 (`120.000` iteraciones + *salt* aleatorio de 16 bytes)** y comparación en tiempo constante (`hmac.compare_digest`). |
| **Tokens de Sesión (`auth.py`)** | **JWT `HS256` de corta duración (`15 min`)** con payload mínimo sin PII y **refresh tokens opacos rotatorios (`30 días`)** con **detección de reutilización** que revoca toda la familia de sesión si un token ya consumido vuelve a presentarse. (La especificación de arquitectura contempla además migración a OAuth 2.1 PKCE con firma asimétrica EdDSA/ES256 en producción). |
| **Transporte en Red** | **TLS 1.3 obligatorio** en producción con recomendación de **Certificate Pinning SPKI** (dos pins con respaldo rotatorio). En Android `buildTypes.release` se exige `usesCleartextTraffic="false"`; el tráfico HTTP `127.0.0.1` queda restringido al perfil `debug` para `adb reverse`. |
| **Almacenamiento Local y Backup** | Cifrado **SQLCipher (AES-256)** con clave en **Android Keystore (TEE/StrongBox)** / **iOS Keychain y Secure Enclave**, más `android:allowBackup="false"` en `AndroidManifest.xml` para evitar copias de seguridad no cifradas en la nube del SO. |
| **Integridad de Mapas Offline** | Verificación mediante checksum criptográfico **`SHA-256`** (`offline_manager.py`) antes de montar paquetes regionales `gzip`. |
| **Zero-PII Logging** | Prohibido registrar coordenadas exactas, tokens o payloads personales en logs de producción o reportes de fallo. |

### 3.3. Anonimización de Reportes Comunitarios y k-Anonimato

- **Desvinculación:** el reporte redistribuido públicamente no expone `user_id`, correo electrónico ni identificador permanente de terminal; los votos y la reputación anti-abuso se mantienen separados en backend y permiten anonimización independiente.
- **k-Anonimato y *Road-Snapping*:** las coordenadas comunitarias se ajustan a la vía pública evitando entradas privadas/garajes, redondeando marcas temporales y exigiendo un umbral mínimo **$k \ge 5$** en capas estadísticas agregadas.
- **Protección de domicilio y trabajo (*Endpoint Trimming*):** en cualquier contribución estadística futura habilitada por el usuario, se recorta obligatoriamente un radio de **300–500 m** alrededor del origen y del destino (`RNF-08`).

### 3.4. Gestión Transparente de Permisos y Derechos ARSULIPO

- **Permisos bajo demanda con *Pre-Permission Rationale*:**
  - `ACCESS_FINE_LOCATION` / *When In Use*: solo al iniciar conducción; funciona con pantalla apagada mediante `ForegroundService` (`FOREGROUND_SERVICE_LOCATION`).
  - `ACCESS_BACKGROUND_LOCATION` / *Always*: **opcional**, nunca exigida para navegar.
  - `CAMERA` (`ROAD AI`), `RECORD_AUDIO` (botón explícito de voz, prohibida escucha continua en segundo plano), `BLUETOOTH_CONNECT` (audio vehículo HFP/A2DP) y `POST_NOTIFICATIONS`.
- **Derechos RGPD / LOPDGDD (ARSULIPO) implementados en API:**
  - **Acceso y Portabilidad (`GET /v1/privacy/export`, arts. 15 y 20 RGPD):** exporta ajustes, reputación, favoritos, vehículos, estadísticas mensuales, reportes y confirmaciones del usuario.
  - **Supresión (`POST /v1/privacy/erase`, art. 17 RGPD):** elimina ajustes, cuenta (`auth_accounts`), `refresh_tokens`, favoritos, vehículos, estadísticas, suscripción y reputación, y **anonimiza** (`user_id = NULL`, `note_es = NULL`) los reportes y confirmaciones previas para conservar integridad estadística sin rastro personal, dejando únicamente un apunte técnico de auditoría (`GDPR_ERASURE`).
  - En diseño móvil se incluyen adicionalmente exportación `JSON`/`CSV`/`GPX 1.1`, revocación granular de consentimientos (arts. 7.3 y 21 RGPD) y limitación del tratamiento (art. 18 RGPD).

### 3.5. EIPD (Art. 35 RGPD), OWASP MASVS / ASVS y OBD-II Solo Lectura

1. **Evaluación de Impacto en Protección de Datos (EIPD / DPIA):** preceptiva antes del lanzamiento comercial conforme al **art. 35 RGPD** y criterios AEPD por concurrir geolocalización continua, visión artificial en vía pública (`ROAD AI`) y evaluación de reputación comunitaria; si alguna función futura mantuviera riesgo residual alto, aplicaría consulta previa (art. 36 RGPD).
2. **Auditoría OWASP:** verificación objetivo frente a **OWASP MASVS v2.1** (Storage, Crypto, Auth, Network, Platform, Code, Resilience y **MASVS-Privacy / Network Privacy Assert**) y **OWASP ASVS v4.0.3 Nivel 2** en backend, más plan de notificación de brechas a la AEPD en **$\le 72\text{ horas}$** (arts. 33–34 RGPD).
3. **Invariante de Seguridad Vehicular — OBD-II Estrictamente Solo Lectura:**
   - Implementado de forma uniforme en Python (`backend/roadguard_api/obd2_parser.py`), Kotlin (`Obd2ReadOnlyParser.kt`) y Swift (`Obd2ReadOnlyParser.swift`).
   - Lista blanca exclusiva de **5 PIDs pasivos de Modo 01**: `010D` (velocidad), `010C` (rpm), `0105` (temperatura refrigerante), `012F` (nivel de combustible) y `0142` (tensión del módulo).
   - Rechazo tajante (`HTTP 422 OBD_READ_ONLY_VIOLATION` y excepción local) frente a cualquier comando de escritura, borrado de códigos o configuración de bus (`04` Clear DTCs, `02`, `08`, `2E`, `2F`, `31`, `3B`, `ATSH`, `ATSET`, `ATSP`, `ATZ`, etc.).
   - El módulo auxiliar de seguridad en Android (`:watchdog`, `com.roadguard.watchdog`) tampoco declara permiso `INTERNET`, garantizando aislamiento total sin exfiltración de red.
