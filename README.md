# Business Process Automation Platform with Document Capture — Case Study

**Engineered by [Kamil Slodki](https://www.linkedin.com/in/kamil-adrian-slodki/)** · Valencia, España · Remote-first

**Plataforma SaaS B2B de automatización de procesos empresariales con captura documental inteligente y workflow visual end-to-end: ingesta multi-canal de documentos (escaneo móvil cross-device vía QR · upload web · cámara nativa con quality detection en tiempo real para blur · brillo · alineación · cobertura) → OCR resiliente con extracción estructurada por tipo de documento (identificación · bancario · permisos · certificados sectoriales · documentación específica por rol) + claim atómico SQL + watchdog APScheduler que rescata jobs stuck + semáforo per-worker para concurrencia controlada → validación cruzada automática entre documentos (nombres coinciden entre identificación + permiso + bancario · fechas en vigor · titularidad bancaria contra usuario registrado · umbrales configurables) → formularios digitales con firma electrónica + verificación de campos obligatorios + reglas per-profile (campos visibles, ocultos, requeridos según rol) → notificaciones automatizadas por email (recordatorios de inactividad + rechazos con motivo + alertas a equipo administrador, con masking de PII en todos los logs) → exportación de expediente completo a downstream (ZIP estructurado + upload paralelo a shared drive del cliente con OAuth2 auto-refresh) → panel admin con dashboard de estado, badges visuales, FSM workflow centralizada con separación de transiciones admin/user y audit log append-only. Stack: FastAPI + React 19 + Vite + Tailwind v4 + TypeScript + PostgreSQL + Tesseract OCR + Fernet encryption + blind index SHA256 + APScheduler + JWT + bcrypt + SMTP + Google Drive OAuth2. 17 invariantes documentadas + Threat Model STRIDE + Disaster Recovery RTO 4-8h + audit interno con score 9.6/10 + harness E2E OCR con perfiles paralelos en docker compose.**

[![Type](https://img.shields.io/badge/type-case%20study%20%C2%B7%20anonymized-blue.svg)](#sobre-este-case-study)
[![Status](https://img.shields.io/badge/status-en%20producci%C3%B3n%20%C2%B7%20visual%20workflow%20activo-success.svg)](#estado)
[![Role](https://img.shields.io/badge/role-AI%20Systems%20Engineer%20%C2%B7%20Production%20LLM-blueviolet.svg)](#contacto)
[![Engineering Doctrine](https://img.shields.io/badge/engineering%20doctrine-5%20protocols-9cf.svg)](#sistema-operativo-de-ingeniería-del-autor)
[![Automation](https://img.shields.io/badge/automation-document%20capture%20%2B%20OCR%20%2B%20cross--validation%20%2B%20e--signature-9cf.svg)](#stack-técnico)
[![Stack](https://img.shields.io/badge/stack-FastAPI%20%7C%20React%2019%20%7C%20PostgreSQL%20%7C%20Tesseract%20%7C%20Fernet-informational.svg)](#stack-técnico)
[![Compliance](https://img.shields.io/badge/compliance-PII%20encryption%20%C2%B7%20RGPD%20%C2%B7%20STRIDE%20%C2%B7%20audit%20log-orange.svg)](#compliance-y-seguridad)

<sub>Última actualización: 2026-12-23</sub>

<table>
<tr>
<td align="center" width="25%"><sub>CAPTURA DOCUMENTAL MULTIMODAL</sub><br/><b>3 canales de ingesta</b><br/><sub>escaneo móvil cross-device QR · upload web · cámara nativa con quality detection en tiempo real (blur · brillo · alineación · cobertura) · feedback visual al usuario pre-captura</sub></td>
<td align="center" width="25%"><sub>OCR ENGINEERING RESILIENTE</sub><br/><b>1 service por tipo de documento</b><br/><sub>extracción estructurada · claim atómico SQL anti-race · watchdog APScheduler rescata jobs stuck · semáforo per-worker · retry con backoff · 3 intentos máx + fallback a OCR_FAILED con nota auditoría</sub></td>
<td align="center" width="25%"><sub>CROSS-VALIDATION AUTOMÁTICA</sub><br/><b>Nombres · fechas · titularidad</b><br/><sub>match entre documentos · fechas en vigor · umbrales configurables · titularidad bancaria contra usuario · firma digital + verificación campos · reglas per-profile · single source of truth para constantes</sub></td>
<td align="center" width="25%"><sub>DISCIPLINA INSTITUCIONAL</sub><br/><b>17 invariantes · STRIDE · DR RTO 4-8h</b><br/><sub>PII encryption Fernet + blind index SHA256 · audit log append-only · FSM centralizada con role-projected transitions · 13 ADRs · 6 runbooks operativos · audit score 9.6/10</sub></td>
</tr>
</table>

> **Para founding / staff AI roles** — pipeline OCR resiliente en producción con patterns de production engineering (claim atómico SQL para prevenir race conditions cross-worker · watchdog APScheduler que rescata jobs stuck con retry budget + nota auditoría · semáforo per-worker para limitar concurrencia Tesseract bajo carga · image quality detection pre-OCR para feedback visual en tiempo real al usuario · doc classifier automático que mapea document_type esperado vs detectado · 1 service por tipo de documento con utilities comunes, no mega-OCR), PII engineering avanzada (Fernet encryption transparente vía SQLAlchemy custom type + blind index SHA256 para exact-match queries sin desencriptar · PII masking en logs · INV-017 enforced en queries), arquitectura modular con 17 invariantes documentadas (INV-001..INV-017) validables vía grep + Threat Model STRIDE como artefacto operacional, single-point auth (JWT decode SOLO en `app/security/<centralized_auth_module>` para prevenir auth bypass cross-module).
>
> **Para clientes B2B / fractional CTO** — case-study de delivery completo a operador B2B con workflow administrativo regulado por rol: sistema reemplazando proceso manual basado en mensajería instantánea (alto volumen de mensajería operativa) + Excel + emails descoordinados por automatización end-to-end visual con OCR + validación cruzada + firma digital + notificaciones automatizadas, 13 ADRs versionadas con plantilla fija, 6 auditorías profundas con score 9.6/10, arc42 completo + C4 diagrams + Threat Model STRIDE + Disaster Recovery con RTO 4-8h documentado y probado, 6 runbooks operativos entregados, sistema multi-tenant con múltiples perfiles configurables que filtran documentación requerida y formularios obligatorios dinámicamente, integración OAuth2 con auto-refresh a shared drive del cliente downstream, infraestructura compartida en VPS con Docker Compose y backup procedure diario probado en múltiples disaster recovery drills. Reducción medida del tiempo de proceso administrativo de varios días a menos de 48 horas.

---

## Sobre este case-study

Este repositorio describe una **plataforma SaaS B2B de automatización de procesos empresariales con captura documental + validación cruzada + firma digital + notificaciones email**. El sistema reemplaza un proceso administrativo manual basado en mensajería instantánea + Excel + emails descoordinados por un workflow visual end-to-end automatizado: el usuario final sube documentos por escaneo móvil / web / cámara, el sistema extrae datos vía OCR resiliente, valida cruzadamente nombres + fechas + titularidad entre documentos, presenta formularios digitales con firma electrónica que respetan reglas per-profile, dispara notificaciones email automáticas según eventos (rechazo · expediente completo · inactividad · alertas a equipo administrador), y al cerrar el proceso exporta el expediente completo a un sistema downstream del cliente.

**Identidad del cliente, sector específico, ubicaciones geográficas, nombres comerciales del programa, nombres de empresas asociadas downstream, terminología regulatoria sectorial específica, identificadores de shared drive y volúmenes absolutos del negocio del cliente no se mencionan** por consideraciones contractuales. La narrativa técnica aplica al patrón general "business process automation con captura documental + cross-validation + e-signature + notifications" — extrapolable a múltiples verticales con procesos administrativos regulados por rol (HR onboarding multi-perfil · KYC compliance financiero · vendor due diligence procurement · contract intake legal · healthcare patient intake · insurance claim processing · real estate due diligence · education enrollment · supplier onboarding multi-sectorial · servicios profesionales regulados con documentación obligatoria por rol).

**Estado**: plataforma **en producción** con workflow visual activo. múltiples perfiles configurables de usuario en operación. Process time medido reducido sustancialmente respecto al proceso manual (objetivo declarado en alcance). Firma automática de documentos contractuales en producción. 13 ADRs versionadas. 1 200+ tests de backend. arc42 completo. 6 auditorías internas con score 9.6/10. Disaster Recovery probado en drills reales. Harness E2E OCR ejecutable en docker compose local con múltiples perfiles paralelos en ~30s.

---

## El problema

El cliente operaba con un proceso administrativo manual completamente basado en mensajería instantánea (un volumen estimado de alto volumen de mensajería operativa entre administradores y usuarios finales) + fotos enviadas sin estructura + PDFs editados de forma incorrecta + emails descoordinados + Excel local como tracker maestro. Cada proceso administrativo implicaba varias horas diarias de tareas manuales del equipo administrador (validación visual de documentos · re-solicitud de correcciones · transcripción a Excel · empaquetado para envío al sistema downstream del cliente). Process time típico: varios días por proceso. Antipatrones sistémicos al automatizar este tipo de flujo:

| Antipatrón sistémico de la industria | Patrón aplicado en este proyecto |
|---|---|
| Captura documental por un solo canal (web upload) → usuarios con baja alfabetización digital no pueden completar el proceso, abandonan, vuelven a mensajería instantánea | **Captura multimodal con cross-device QR** — el usuario escanea un QR desde móvil que abre el portal con la sesión ya autenticada, captura con cámara nativa, vuelve al desktop con upload sincronizado. Triple opción: scan móvil · upload web · cámara directa |
| Quality detection post-upload → usuario sube foto borrosa, OCR falla, sistema rechaza, usuario reintenta sin saber qué hizo mal | **Image quality detection en tiempo real pre-captura** (`image_quality_service`) — Laplacian variance < 100 → blurry · mean pixel 40-240 → bien iluminado · edge density → documento detectado · área 20-95 % del frame → bien encuadrado · feedback visual en < 500 ms guía al usuario antes de disparar el shutter |
| OCR sincrónico bloqueante → upload muere si Tesseract crashea por OOM bajo burst de uploads concurrentes | **OCR resiliente con claim atómico + watchdog** — `UPDATE documents SET status='processing_ocr' WHERE status='uploaded' RETURNING id` previene race entre workers · `OCR_SEMAPHORE = threading.Semaphore(N)` limita concurrencia · APScheduler watchdog cada 2 min rescata jobs stuck > 5 min con retry budget máx 3 intentos · fallback a OCR_FAILED con nota auditoría para revisión manual |
| 1 mega-service OCR todopoderoso → cada nuevo tipo de documento requiere modificar el monolito, riesgo de regresión cross-tipo | **1 service por tipo de documento + common utils** — `ocr_account_number.py` · `ocr_credential.py` · `ocr_sectoral_cert_a.py` · `ocr_sectoral_device_b.py` · `ocr_secondary_id.py` · cada uno con su lógica de parseo específica + `ocr_common.py` con utilidades compartidas (DNI/NIE validation · MRZ parsing · date normalization) |
| Validación documental sin cross-checks → DNI dice "Juan Pérez", carnet dice "John Perez", certificado bancario dice "Juan Perez García" → sistema acepta los tres · expediente queda inconsistente | **Cross-validation automática** — `validation_service.py` verifica nombres entre documentos (con tolerance configurable para acentos/abreviaciones) · fechas en vigor · titularidad bancaria contra usuario · umbral mínimo de puntos configurable desde panel admin (no hardcoded) |
| FSM workflow con un solo `getAvailableTransitions()` global → UI muestra al usuario botones que su rol no puede ejecutar, BD rechaza con error opaco | **FSM role-projected** — `ONBOARDING_TRANSITIONS` centralizada · `getAdminTransitions()` y `getUserTransitions()` separadas y testeables · validación en boundary HTTP + enforced en BD vía service layer · transición desde cualquier estado a REJECTED + REJECTED → restart |
| PII (DNI · account number · identificador secundario) almacenado en plaintext → breach expone identidades · búsquedas por DNI con LIKE funcionan pero violan el principio least-disclosure | **Fernet encryption transparente + blind index SHA256** — `EncryptedString` SQLAlchemy custom type cifra/descifra automáticamente · `dni_hash = SHA256(KEY + dni)` único permite exact-match queries sin desencriptar · `dni` NO permite LIKE (INV-017) · PII masking en todos los logs (`mask_email` · `mask_dni` · `mask_phone`) |
| JWT decode disperso en múltiples routers → cambio de algoritmo o rotación de secret requiere cazar todas las llamadas · vulnerabilidad latente si un router olvida validar expiración | **Single-point JWT decode** (INV-002) — `jwt.decode` SOLO en `app/security/<centralized_auth_module>` · todos los routers usan `Depends(get_current_user)` · cambios de algoritmo o rotación de secret tocan 1 archivo, no N |
| Datetime naive (sin timezone) en código + migraciones → comparativas dan resultados erróneos según el TZ del worker · audit log con timestamps no fiables | **`datetime.now(timezone.utc)` enforced** (INV-004) en todo el codebase · schema con `DateTime(timezone=True)` · pre-commit hook detecta `datetime.now()` sin tz · audit log timestamps confiables |
| Pool de conexiones BD hardcoded → bajo burst de admin tasks la app exhausta `max_connections` de Postgres · queries cuelgan 30s antes de timeout | **Pool calculado conservadoramente** (INV-010) — `DB_POOL_SIZE × DB_MAX_OVERFLOW × WORKERS ≤ 60 % de max_connections` · expuesto vía env vars para tuneo en producción sin redeploy · `pool_recycle=3600` evita conexiones zombie |
| Errores en BackgroundTasks / threads daemon / APScheduler invisibles para admin → notificaciones críticas fallan silenciosamente durante meses | **`notify_background_exception(exc, operation, context)` obligatorio** (INV-015) en cada `except` de código fuera del HTTP cycle · email rate-limited a admin · Sentry si configurado · PII masking igual que alertas HTTP |
| Reglas per-profile dispersas en código (frontend pide salario, backend acepta sin requerirlo, PDF muestra, email a downstream lee de otro sitio) → drift inevitable | **Single source of truth per-profile** (INV-014) — reglas centralizadas (salario requerido solo perfil A · PDF blanquea solo en algunos perfiles · email a downstream lee el form_data completo siempre) · frontend + backend + PDF generator + email service todos consultan el mismo módulo |

---

## La solución arquitectónica

Workflow end-to-end de automation en **8 capas** con responsabilidades estrictamente separadas. Cada capa testeable, deployable y rolleable de forma aislada. Combina **captura sincrónica** (upload + OCR pickup atómico) con **procesos asíncronos** (background OCR · scheduled reminders · daily backups · cleanup jobs).

1. **Capture Tier (multimodal)** — 3 canales de ingesta: (a) escaneo móvil cross-device con QR + sesión sincronizada · (b) upload web tradicional · (c) cámara nativa con `image_quality_service` que detecta blur / brillo / encuadre en tiempo real y guía al usuario antes del shutter.

2. **OCR Pipeline Tier (resiliente)** — `ocr_service.py` despachador + 1 service por tipo (`ocr_account_number` · `ocr_credential` · `ocr_sectoral_cert_a` · `ocr_sectoral_device_b` · `ocr_secondary_id`) + `ocr_common` con utilidades + `ocr_watchdog` APScheduler scheduler. Claim atómico SQL + semáforo per-worker + retry budget + fallback con nota auditoría.

3. **Cross-Validation Tier** — `validation_service.py` verifica nombres entre documentos · fechas en vigor · titularidad bancaria contra usuario · umbrales configurables · `doc_classifier` mapea tipo esperado vs detectado vía heurísticas OCR (keywords + MRZ + layout).

4. **PII Persistence Tier** — `EncryptedString` SQLAlchemy custom type aplica Fernet transparentemente sobre campos sensibles (DNI · account number · secondary national id) · `dni_hash = SHA256(KEY + value)` blind index permite exact-match sin desencriptar · `pii.py` con masking functions para todos los logs.

5. **Forms + e-Signature Tier** — 5 formularios obligatorios con campos dinámicos según `FormType.applies_to` (algunos perfiles solo necesita 4, otros perfiles necesitan 5 con variantes, etc.) · firma simple en fase 1 (avanzada/cualificada en roadmap) · `form_service.py` valida cumplimentación + firma antes de marcar submission como `signed`.

6. **FSM Workflow Tier (role-projected)** — 10 estados centralizados en `app/models/subject.py` con `ONBOARDING_TRANSITIONS` dict · `getAdminTransitions()` y `getUserTransitions()` separadas · transición a REJECTED desde cualquier estado · REJECTED → restart · status badges visuales en panel admin.

7. **Notifications Tier (event-driven)** — 5 tipos documentados (U1 recordatorio inactividad usuario · U2 documento rechazado con motivo · A1 expediente completo a admin · A2 solicitud contrato generada · A3 alerta inactividad prolongada a admin) · SMTP con `notification_service.py` único · PII masking · deduplicación por cooldown.

8. **Export + Downstream Tier** — al completar el workflow, `export_service.py` genera ZIP estructurado del expediente + `google_drive_service.py` sube en paralelo a shared drive del cliente downstream con OAuth2 Auto-refresh · mapping perfil → subcarpeta dinámica.

Capas transversales:
- **Audit Log append-only** (`audit_service.py`) — cada acción registrada con `who/what/when` para compliance regulatoria, indexado por user/action/date · query <100 ms para reconstrucción de timeline.
- **Error Notification Middleware** — captura 5xx HTTP + `notify_background_exception` para errores fuera del HTTP cycle (threads daemon · APScheduler · BackgroundTasks) · rate-limited · PII masked.
- **Security Headers Middleware** — ASGI puro · X-Frame-Options · CSP · HSTS · Referrer-Policy · Permissions-Policy.

---

## Arquitectura — notación C4

### Nivel 1 — Contexto

```mermaid
flowchart TB
    subgraph actors["Actors"]
        USER["End User<br/>(uploads documentos<br/>via mobile / web / cámara)"]
        ADMIN["Admin (HR)<br/>(valida documentos · gestiona<br/>workflow · exporta a downstream)"]
        DOWNSTREAM["Sistema downstream<br/>(consume expedientes<br/>completados)"]
    end

    subgraph platform["Business Process Automation Platform"]
        SYS["Sistema SaaS B2B<br/>(captura + OCR + validación<br/>+ firma + notificaciones + export)"]
    end

    subgraph ext["External Systems"]
        AUTH["Auth Provider<br/>JWT + bcrypt"]
        DB["PostgreSQL<br/>Fernet encryption + RLS"]
        SMTP["SMTP Provider<br/>email notifications"]
        DRIVE["Shared Drive<br/>OAuth2"]
        OCR_ENG["OCR Engine<br/>Tesseract + Pillow"]
        MON["Monitoring<br/>Sentry + UptimeRobot"]
    end

    USER -->|scan móvil QR<br/>upload web<br/>cámara nativa| SYS
    ADMIN -->|panel admin<br/>FSM workflow| SYS
    SYS -->|autenticación| AUTH
    SYS <-->|PII encrypted<br/>blind index queries| DB
    SYS -->|OCR pipeline<br/>1 service por tipo| OCR_ENG
    SYS -->|5 tipos notification<br/>masked PII| SMTP
    SYS -->|expediente ZIP<br/>OAuth2 auto-refresh| DRIVE
    DRIVE -->|consume| DOWNSTREAM
    SYS -->|5xx + bg exceptions<br/>structured logs| MON

    classDef actor fill:#7C4DFF,stroke:#651FFF,color:white
    classDef platform fill:#2962FF,stroke:#1E88E5,color:white
    classDef external fill:#757575,stroke:#9E9E9E,color:white

    class USER,ADMIN,DOWNSTREAM actor
    class SYS platform
    class AUTH,DB,SMTP,DRIVE,OCR_ENG,MON external
```

### Nivel 2 — Container

```mermaid
flowchart TB
    subgraph platform["Business Process Automation Platform"]
        subgraph capture["Capture Tier (multimodal)"]
            SCAN_MOBILE["Mobile Scan<br/>QR cross-device<br/>sync session"]
            WEB_UPLOAD["Web Upload<br/>file picker"]
            CAMERA["Camera Native<br/>+ quality detection<br/>blur · brillo · alineación"]
            IMG_QUALITY["Image Quality Service<br/>Laplacian · histogram · edges"]
        end

        subgraph ocr_tier["OCR Pipeline Tier"]
            OCR_DISP["OCR Dispatcher<br/>auto-orientation"]
            OCR_IDENT["OCR Identification<br/>(DNI/NIE · MRZ)"]
            OCR_BANK["OCR Account Cert<br/>(account number + bank mapping)"]
            OCR_CREDENTIAL["OCR Credential<br/>(front/back · dates)"]
            OCR_SECTORAL["OCR Domain-Specific Docs<br/>(role-specific)"]
            OCR_WATCHDOG["OCR Watchdog<br/>APScheduler · claim atomic<br/>· semaphore · retry"]
            DOC_CLASS["Doc Classifier<br/>expected vs detected"]
        end

        subgraph validation["Cross-Validation Tier"]
            NAME_MATCH["Name Match<br/>(tolerance · accents)"]
            DATE_VALID["Date Validation<br/>(vigor · expiration)"]
            OWNERSHIP["Ownership Check<br/>(bank vs user)"]
            THRESHOLDS["Configurable Thresholds<br/>(panel admin)"]
        end

        subgraph forms_tier["Forms + e-Signature Tier"]
            FORM_CATALOG[("Form Catalog<br/>applies_to per profile")]
            FORM_RENDER["Form Renderer<br/>dynamic fields per profile"]
            SIG_SERVICE["Signature Service<br/>simple · advanced roadmap"]
        end

        subgraph fsm_tier["FSM Workflow Tier"]
            FSM_TRANS[("Onboarding Transitions<br/>10 estados centralizados")]
            FSM_ADMIN["getAdminTransitions"]
            FSM_USER["getUserTransitions"]
            STATUS_BADGES["Status Badges UI"]
        end

        subgraph persistence["PII Persistence Tier"]
            ENC_STRING["EncryptedString<br/>Fernet transparent"]
            BLIND_INDEX["Blind Index<br/>SHA256(KEY+value)"]
            PII_MASK["PII Masking<br/>logs · errors · exports"]
            AUDIT_LOG[("Audit Log<br/>append-only")]
        end

        subgraph notif["Notifications Tier"]
            NOTIF_SERVICE["Notification Service<br/>5 tipos (U1·U2·A1·A2·A3)"]
            COOLDOWN["Deduplication Cooldown"]
            SMTP_SENDER["SMTP Sender"]
        end

        subgraph export_tier["Export + Downstream Tier"]
            EXPORT_ZIP["Export ZIP<br/>structured dossier"]
            DRIVE_UPLOAD["Drive Upload<br/>OAuth2 auto-refresh"]
            PROFILE_FOLDER["Profile → Folder<br/>mapping"]
        end

        subgraph cross["Cross-cutting"]
            ERR_NOTIF["Error Notification<br/>HTTP + background"]
            SEC_HEADERS["Security Headers<br/>X-Frame · CSP · HSTS"]
            HEALTH["Health Endpoints<br/>/health /health/deps"]
        end
    end

    subgraph external["External Systems"]
        EXT_DB[("PostgreSQL")]
        EXT_SMTP["SMTP"]
        EXT_DRIVE["Shared Drive"]
        EXT_OCR["Tesseract"]
        EXT_MON["Sentry"]
    end

    SCAN_MOBILE --> WEB_UPLOAD
    CAMERA --> IMG_QUALITY
    WEB_UPLOAD --> OCR_DISP
    CAMERA --> OCR_DISP
    SCAN_MOBILE --> OCR_DISP
    OCR_DISP --> DOC_CLASS
    DOC_CLASS --> OCR_IDENT
    DOC_CLASS --> OCR_BANK
    DOC_CLASS --> OCR_CREDENTIAL
    DOC_CLASS --> OCR_SECTORAL
    OCR_DISP <--> EXT_OCR
    OCR_WATCHDOG -.->|rescue stuck| OCR_DISP

    OCR_IDENT --> NAME_MATCH
    OCR_BANK --> OWNERSHIP
    OCR_CREDENTIAL --> DATE_VALID
    NAME_MATCH --> THRESHOLDS
    DATE_VALID --> THRESHOLDS
    OWNERSHIP --> THRESHOLDS

    THRESHOLDS --> FSM_TRANS
    FORM_CATALOG --> FORM_RENDER
    FORM_RENDER --> SIG_SERVICE
    SIG_SERVICE --> FSM_TRANS
    FSM_ADMIN --> FSM_TRANS
    FSM_USER --> FSM_TRANS
    FSM_TRANS --> STATUS_BADGES

    FSM_TRANS --> AUDIT_LOG
    ENC_STRING <--> EXT_DB
    BLIND_INDEX <--> EXT_DB
    AUDIT_LOG <--> EXT_DB
    ENC_STRING -.->|read mask| PII_MASK

    FSM_TRANS --> NOTIF_SERVICE
    NOTIF_SERVICE --> COOLDOWN
    COOLDOWN --> SMTP_SENDER
    SMTP_SENDER <--> EXT_SMTP

    FSM_TRANS -.->|COMPLETED| EXPORT_ZIP
    EXPORT_ZIP --> PROFILE_FOLDER
    PROFILE_FOLDER --> DRIVE_UPLOAD
    DRIVE_UPLOAD <--> EXT_DRIVE

    ERR_NOTIF <--> EXT_MON
    ERR_NOTIF --> SMTP_SENDER

    classDef capt fill:#FF6D00,stroke:#FF9100,color:white
    classDef ocr fill:#2962FF,stroke:#1E88E5,color:white
    classDef val fill:#D32F2F,stroke:#B71C1C,color:white
    classDef form fill:#7C4DFF,stroke:#651FFF,color:white
    classDef fsm fill:#00BFA5,stroke:#1DE9B6,color:white
    classDef pers fill:#388E3C,stroke:#1B5E20,color:white
    classDef notifc fill:#F57C00,stroke:#E65100,color:white
    classDef expor fill:#9C27B0,stroke:#6A1B9A,color:white
    classDef crossc fill:#5D4037,stroke:#3E2723,color:white
    classDef external fill:#757575,stroke:#9E9E9E,color:white

    class SCAN_MOBILE,WEB_UPLOAD,CAMERA,IMG_QUALITY capt
    class OCR_DISP,OCR_IDENT,OCR_BANK,OCR_CREDENTIAL,OCR_SECTORAL,OCR_WATCHDOG,DOC_CLASS ocr
    class NAME_MATCH,DATE_VALID,OWNERSHIP,THRESHOLDS val
    class FORM_CATALOG,FORM_RENDER,SIG_SERVICE form
    class FSM_TRANS,FSM_ADMIN,FSM_USER,STATUS_BADGES fsm
    class ENC_STRING,BLIND_INDEX,PII_MASK,AUDIT_LOG pers
    class NOTIF_SERVICE,COOLDOWN,SMTP_SENDER notifc
    class EXPORT_ZIP,DRIVE_UPLOAD,PROFILE_FOLDER expor
    class ERR_NOTIF,SEC_HEADERS,HEALTH crossc
    class EXT_DB,EXT_SMTP,EXT_DRIVE,EXT_OCR,EXT_MON external
```

---

## Stack técnico

| Capa | Tecnología | Rol |
|---|---|---|
| **Backend** | Python 3.11 + FastAPI | Routers thin + services con business logic + models SQLAlchemy + schemas Pydantic |
| **ORM** | SQLAlchemy 2.0 + Alembic | Migraciones versionadas · `EncryptedString` custom type · pool configurable vía env |
| **Frontend** | React 19 + Vite 7 + TypeScript strict | App SaaS · panel admin · portal end-user · mobile scan cross-device |
| **UI** | Tailwind CSS v4 + Radix UI primitives + custom Layout | Componentes accesibles · sidebars admin/user · badges de estado FSM |
| **State + HTTP** | axios con interceptors + react-router-dom + AuthContext | `authApi` · `portalApi` · `hrApi` separados · ProtectedRoute role-based guard |
| **OCR Engine** | Tesseract + pytesseract + Pillow + pdf2image | 1 service por tipo de documento + common utils + watchdog APScheduler |
| **Image Quality** | OpenCV-style heuristics (Laplacian variance · histogram · edge detection · perspective correction) | Pre-OCR detection · feedback visual al usuario en tiempo real |
| **Database** | PostgreSQL 16 | Fernet encryption transparente · blind index hash · audit log append-only |
| **PII Encryption** | Fernet (cryptography) + SHA256 blind index | Transparent encryption · exact-match sin descifrar · INV-017 enforced |
| **Auth** | JWT (jose) + bcrypt + rate limiting | Single-point decode (INV-002) · role-based guards · ProtectedRoute en frontend |
| **Background Jobs** | APScheduler | Watchdog OCR · reminders · cleanup · backups orchestration |
| **Email** | SMTP + Jinja2 templates | 5 tipos notification · PII masking · cooldown deduplication |
| **Cloud Storage** | Google Drive API + OAuth2 con auto-refresh tokens | Auto-refresh tokens · mapping perfil → subcarpeta · upload background |
| **Testing** | pytest + httpx + harness E2E OCR docker compose | Suite con cobertura completa de paths críticos · múltiples perfiles paralelos ~30s |
| **Monitoring** | Sentry + UptimeRobot + ErrorNotificationMiddleware | 5xx + bg exceptions · structured JSON logs · `/health` + `/health/deps` |
| **Container** | Docker Compose (dev · test · vps · prod) | 4 compose files separados · dev hot reload · test isolation · prod overlay |
| **Disaster Recovery** | `pg_dump -Fc` daily + uploads tarball + documented runbook | RTO 4-8h probado en drills · 7 días retention |

---

## Workflows principales

### Workflow A — Captura + OCR + Cross-Validation (sync + async)

```mermaid
sequenceDiagram
    actor U as End User
    participant CAM as Camera / Upload
    participant IQ as Image Quality
    participant API as POST /documents/upload
    participant DB as PostgreSQL
    participant SEM as OCR Semaphore
    participant OCR as OCR Pipeline
    participant CLASS as Doc Classifier
    participant VAL as Cross-Validation
    participant LEDGER as Audit Log

    U->>CAM: abre cámara o selecciona archivo
    CAM->>IQ: frame realtime
    IQ-->>CAM: feedback (blur · brillo · alineación · cobertura)
    U->>CAM: dispara shutter
    CAM->>API: POST archivo + document_type
    API->>DB: INSERT document (status=uploaded)
    API-->>U: 202 Accepted (background OCR)

    Note over SEM,OCR: Background job (async)
    OCR->>DB: UPDATE documents SET status='processing_ocr'<br/>WHERE id=X AND status='uploaded'<br/>RETURNING id
    alt rows affected = 1 (claim ok)
        OCR->>SEM: acquire (per-worker)
        OCR->>OCR: ejecutar Tesseract por tipo
        OCR->>CLASS: verificar tipo esperado vs detectado
        alt match
            OCR->>VAL: cross-check nombres · fechas · titularidad
            VAL-->>OCR: validation result
            OCR->>DB: UPDATE status='ocr_completed' + extracted_data
            OCR->>LEDGER: append (action=OCR_COMPLETED)
        else mismatch
            OCR->>DB: UPDATE status='ocr_completed' + warning
            OCR->>LEDGER: append (action=DOC_TYPE_MISMATCH)
        end
        OCR->>SEM: release
    else rows affected = 0 (otro worker ya tomó el job)
        OCR->>OCR: skip (idempotente)
    end

    Note over OCR,LEDGER: Watchdog (APScheduler · cada 2 min)
    OCR->>DB: SELECT documents WHERE status='processing_ocr'<br/>AND ocr_started_at < NOW() - 5min
    alt stuck jobs found
        OCR->>OCR: reset a uploaded (si attempts < 3)
        OCR->>OCR: o marcar OCR_FAILED (si attempts ≥ 3)
        OCR->>LEDGER: append (action=OCR_WATCHDOG_RESCUE o OCR_FAILED)
    end
```

### Workflow B — Forms + e-Signature + FSM Workflow

```mermaid
sequenceDiagram
    actor U as End User
    participant API as API Forms
    participant CAT as Form Catalog
    participant RENDER as Form Renderer
    participant SIG as Signature Service
    participant FSM as FSM Transitions
    participant DB as PostgreSQL
    participant LEDGER as Audit Log
    participant NOTIF as Notification Service

    U->>API: GET /portal/forms?profile=X
    API->>CAT: load forms WHERE applies_to includes X
    CAT-->>API: lista de formularios + campos dinámicos per profile
    API-->>U: form schemas

    U->>RENDER: rellena campos obligatorios
    RENDER->>RENDER: validar campos required client-side
    U->>SIG: firma digital (canvas / consent)
    SIG->>API: POST /forms/submit (form_data + signature)
    API->>API: validar campos obligatorios server-side
    API->>API: validar firma presente
    API->>DB: INSERT form_submission status=signed
    API->>LEDGER: append (action=FORM_SIGNED)

    alt todos los forms requeridos están signed
        API->>FSM: validar transición ALLOWED
        alt transition role-projected OK
            FSM->>DB: UPDATE subject.status (PENDING_DOCUMENTS → PENDING_REVIEW)
            FSM->>LEDGER: append (action=STATUS_CHANGED)
            FSM->>NOTIF: trigger A1 (expediente listo para revisión)
            NOTIF->>U: email
        else transition not allowed
            FSM-->>API: 400 invalid transition
        end
    end
```

### Workflow C — Validación admin + Export downstream

```mermaid
sequenceDiagram
    actor ADM as Admin
    participant API as API Validation
    participant FSM as FSM Transitions
    participant DB as PostgreSQL
    participant NOTIF as Notification Service
    participant EXP as Export Service
    participant DRIVE as Drive Upload
    participant LEDGER as Audit Log

    ADM->>API: GET /admin/cases?status=pending_review
    API-->>ADM: lista con badges visuales
    ADM->>API: POST /admin/cases/{id}/validate
    API->>FSM: getAdminTransitions(current)
    alt admin puede aprobar
        FSM->>DB: UPDATE status=APPROVED_HR
        FSM->>LEDGER: append (action=APPROVED)
        FSM->>NOTIF: trigger A2 (solicitud contrato generada)
    else admin rechaza
        FSM->>DB: UPDATE status=REJECTED + reason
        FSM->>NOTIF: trigger U2 (documento rechazado con motivo)
    end

    Note over EXP,DRIVE: Trigger COMPLETED
    EXP->>DB: SELECT subject + responses + signed forms
    EXP->>EXP: build ZIP estructurado
    EXP->>DRIVE: upload con OAuth2 auto-refresh<br/>(en thread daemon, no bloqueante)
    DRIVE->>DRIVE: mapping perfil → subcarpeta
    alt upload OK
        DRIVE->>LEDGER: append (action=DRIVE_UPLOADED)
    else upload fails
        DRIVE->>NOTIF: notify_background_exception (admin alert)
        DRIVE->>LEDGER: append (action=DRIVE_FAILED · retry pending)
    end
```

---

## Retos técnicos resueltos

### 1. OCR silent failures bajo burst de uploads concurrentes

- **Síntoma**: documentos quedaban con status `PROCESSING_OCR` durante horas, sin error logged, sin retry. Usuario veía "pendiente" indefinido. Admin no era avisado.
- **Causa raíz**: bajo burst de uploads, worker original moría por OOM (Tesseract ~400 MB pico por documento) o timeout · documento quedaba con `status=processing_ocr` y `ocr_started_at` antiguo · siguientes workers veían el record y lo skipaban para no entrar en race.
- **Fix**: dos capas. (1) Claim atómico SQL: `UPDATE documents SET status='processing_ocr' WHERE id=X AND status='uploaded' RETURNING id` — si rows affected = 0, otro worker ya tomó el job (idempotente). (2) Watchdog APScheduler cada 2 min: detecta documentos con `ocr_started_at` > 5 min, resetea a `uploaded` si `attempts < 3` para retry, o marca `OCR_FAILED` con nota auditoría si `attempts ≥ 3` para revisión manual del admin. Semáforo `threading.Semaphore(OCR_MAX_CONCURRENT)` limita concurrencia Tesseract a 1 por worker.
- **Lección**: background task failure en distributed systems requiere dos capas: idempotencia atómica en el task boundary (claim pattern) + reconciliación periódica (watchdog) para edge cases de race condition. Single-threaded designs miss this; production systems con concurrency necesitan ambas. Silent failures invisibles transforman en "documentos atascados sin solución" — el watchdog convierte el invisible en actionable alert.

### 2. Datetime timezone invariant cross-codebase

- **Síntoma**: audit log mostraba timestamps en UTC; aplicación arrancada en horario local mostraba 10:00 mientras audit decía 09:00. Comparativas "usuario inició sesión en X" vs "doc creado en Y" daban false timeline gaps.
- **Causa raíz**: `datetime.now()` de Python devuelve naive datetime en TZ del sistema. Migraciones corren en Docker (UTC), tests locales corren en TZ local · mismatch inevitable.
- **Fix**: enforcement estricto en 3 niveles. (1) Todo `datetime.now()` debe ser `datetime.now(timezone.utc)`. (2) Schema con `DateTime(timezone=True)` SQLAlchemy + defaults server-side. (3) Model definitions con lambdas: `default=lambda: datetime.now(timezone.utc)`. (4) Pre-commit hook con regex que rechaza `datetime.now()` sin `timezone.utc`. INV-004 formalizada y validable vía grep.
- **Lección**: timezone bugs son **silenciosos** — los timestamps existen, solo están mal. Enforce en type level + linting level. El single-source-of-truth se extiende al concepto mismo de tiempo. Detectables solo con disciplina sistemática, no con tests funcionales.

### 3. DB connection pool runaway bajo alta concurrencia

- **Síntoma**: deploy a producción · operación admin de validación masiva dispara 40+ requests concurrentes · Postgres queda sin connection slots tras 8-10 requests · queries siguientes cuelgan 30s antes de timeout · usuarios ven "Internal Server Error".
- **Causa raíz**: 4 Gunicorn workers × `pool_size=5` por worker = 20 slots base. Bursts de 3-4 queries paralelas por request (subject + documents relacionados + notifications + audit) agotan overflow budget · nuevas requests esperan indefinido. No había cálculo dimensional consciente.
- **Fix**: cálculo conservador documentado en INV-010. `DB_POOL_SIZE=5` + `DB_MAX_OVERFLOW=10` × 4 workers = 60 slots totales = 60 % de `max_connections=100` Postgres (40 % reserva para admin tasks · backups · monitoring). `pool_recycle=3600` evita conexiones zombie. Todos los valores expuestos como env vars para tunear en producción sin redeploy. Monitoring query: `SELECT count(*) FROM pg_stat_activity WHERE datname='X'` alerta a > 50 slots en uso.
- **Lección**: pool math: `(pool_size + max_overflow) × num_workers ≤ 0.6 × max_connections_postgres`. Documentar el cálculo, exponer knobs vía env, monitorizar uso real. Tests con APScheduler concurrent jobs en mente (scheduler + HTTP workers comparten el mismo pool si está en mismo proceso).

### 4. Background task errors invisibles para admin

- **Síntoma**: validación documental completa, admin UI muestra "notification sent" , pero usuario nunca recibe email. Meses pasan antes de que admin descubre que usuarios no respondían.
- **Causa raíz**: notificación se envía en `BackgroundTasks` context (FastAPI async fuera de HTTP cycle). Errores en `send_email()` se loggean en stdout pero nunca burbujean a Sentry ni alertan a admin · operadores solo monitorean alertas, no application logs continuos.
- **Fix**: wrap todas las background task functions (watchdog · notifications · reminders · cleanup) en try/except que llaman a `notify_background_exception(exc, operation, context)`. Helper queue email a admins (rate-limited 600s per operation · evita spam), logs to Sentry si configurado, mismo PII masking que alertas HTTP. Tested con `@app.on_event("startup")` que verifica el wiring en 4 puntos críticos. INV-015 formalizada como obligatoria.
- **Lección**: background task errors son **invisibles** salvo que se surfaciquen explícitamente. Distinguir "log and continue" (transient · retry automático) de "alert immediately" (logic error persistente). Usar handler dedicado y nombrado que aparece en code review porque es un patrón requerido, no opcional.

### 5. Source-of-truth duplication en workflows multi-stage

- **Síntoma**: tras aprobación, admin podía editar `compensation_field` en formulario "Primary Onboarding Form". Pero campo también vivía en `subjects.form_data` (JSON column). Updates a uno no sincronizaban con el otro · email a downstream leía del wrong source · portal usuario mostraba otro valor.
- **Causa raíz**: `form_data` se creaba al signup (usuario inputaba valor estimado). Formulario se firmaba después con valor editado por admin. No había **un solo write path** · updates ocurrían en dos lugares · drift inevitable.
- **Fix**: single write path declarado. PATCH `/cases/{id}/forms/primary/profile-data` es el ÚNICO endpoint que modifica `subjects.form_data["compensation_field"]`. Form read (`GET /cases/{id}`) surface ese JSON value directamente. Email template y PDF generator ambos leen del mismo `form_data` key. Audit log incluye el cambio. UI deshabilita inline edits en form view · solo HR form submission puede modificar. INV-013 formalizada.
- **Lección**: datos multi-stage (capture → review → send) necesitan un **explicit write boundary** declarado. Declarar qué entity owns cada field (`form_data` owns salario, no una columna separada). Bloquear todos los writes excepto el designated path. Testear que **todos los readers** (email · PDF · UI · export) fetchan del mismo source.

### 6. PDF preview detection por extensión, no por content-type

- **Síntoma**: documento subido como `application/octet-stream` por mobile browser · marcado como `document_type='social_security_proof'` · backend renderizaba HTML `<img src="">` (asumía imagen) · pero archivo real era PDF · browser mostraba imagen rota · usuario confundido.
- **Causa raíz**: `document_type` enum incompleto (9 tipos cubren la mayoría pero no todos los casos). Algunos PDFs vienen sin proper MIME type desde uploads móviles antiguos. Content-Type header poco fiable (mobile browsers a menudo envían MIME genéricos como `application/octet-stream`). Lista hardcodeada por `document_type` (qué tipos son PDF) siempre estaba incompleta.
- **Fix**: storage service salva filename con extensión durante upload. Preview logic verifica extensión primero (`.pdf` → iframe; otra → `<img>`) antes de fallback a stored MIME type. Detected extension persiste en `Document.stored_filename` para futuras referencias. Backward-compat: legacy uploads sin extensión defaultean a image tag con error boundary. INV-016 formalizada.
- **Lección**: **no confiar en MIME types** desde untrusted sources (HTTP uploads móviles). Extension es stored metadata más difícil de spoofear que header. Render preview basado en extensión como signal primario, MIME type como fallback. Log mismatch como warning para ops visibility · no romper UX.

### 7. Firma automática en PDFs de maquetación variable: anclar al texto, no a la página

- **Síntoma**: al estampar la firma del usuario sobre documentos contractuales subidos por administración, algunos documentos quedaron firmados en páginas equivocadas y otros, de una sola página, sin firma visible. Además, la línea de fecha de la firma pisaba el pie de página en las plantillas largas.
- **Causa raíz**: la posición de la firma se derivaba de supuestos sobre la plantilla (número de páginas y coordenadas fijas). Cada plantilla nueva, o un formulario estándar de un tercero con otra maquetación, rompía el supuesto sin producir error.
- **Fix**: la firma se ancla a la etiqueta de firma localizada en el texto extraído del propio PDF (posición horizontal de la etiqueta y altura del pie por página), con aviso al administrador cuando una firma no llega a estamparse. Antes de desplegar, ensayo en memoria sobre los documentos pendientes reales y revisión visual de los recortes; el plan de despliegue pasó una revisión adversarial que encontró un defecto bloqueante en el origen del build, corregido antes de salir.
- **Lección**: en documentos que no controlas, la geometría se lee del documento, no se presupone. Y una firma que no se estampa debe ser un evento visible para alguien, no un PDF que parece correcto.

---

## Decisiones arquitectónicas seleccionadas

### ADR — Single-point JWT decode para stateless authentication

- **Decisión**: toda validación JWT routea a través de un único módulo `app/security/<centralized_auth_module>`; no hay llamadas directas a `jose.jwt.decode()` en routers ni en services.
- **Alternativas evaluadas**: session-based auth con Redis (requiere servicio separado · stateful) · validación distribuida per endpoint (aumenta superficie de ataque · vulnerabilidades latentes si un endpoint olvida validar expiración) · API gateway como proxy (añade complejidad infrastructure).
- **Por qué importa**: previene vulnerabilidades sutiles de auth de surgir cross-codebase. Cuando JWT_SECRET necesita rotación o validación añade token versioning (ej. invalidar tokens tras password reset), un módulo canónico garantiza consistencia. INV-002 enforced y validable vía grep.

### ADR — FSM centralizado con role-projected transitions

- **Decisión**: state machine (`ONBOARDING_TRANSITIONS` dict) definida en models como single source of truth · `getAdminTransitions()` y `getUserTransitions()` separadas · todos los endpoints validan vía `validate_onboarding_transition()` antes de cambiar estado.
- **Alternativas evaluadas**: lógica de estado distribuida per endpoint (10 endpoints × 10 estados = unmaintainable) · external workflow engine (vendor lock-in) · stored procedures (hard to version-control + auditar).
- **Por qué importa**: documentos con lifecycle multi-state (`pending → invalid → pending again`) solo pueden procesarse correctamente si FSM es determinística y enforced en model layer, no en HTTP handlers. Previene estados imposibles como "contract signed sin approval" que bypassarían compliance gates regulatorios. Plus: separación admin/user impide que UI muestre al usuario botones que no puede ejecutar.

### ADR — Append-only audit log con immutable historical record

- **Decisión**: `AuditLog` tabla escrita una vez · nunca UPDATE ni DELETE · 17 tipos de action (`DOC_VALIDATED` · `GDPR_DELETE` · `FORM_SIGNED` · etc.) loggados automáticamente en cada state change.
- **Alternativas evaluadas**: audit trail mutable (vulnerable a tampering) · application-level logs only (unsearchable a escala) · event sourcing puro (over-engineered para compliance).
- **Por qué importa**: GDPR Art. 15 (right of access) e investigación de incidentes requieren probar *quién cambió qué y cuándo*. Log immutable indexado por action/user/driver/date permite reconstruir timeline de cualquier proceso en < 100 ms — no negociable para industrias reguladas con auditorías externas.

### ADR — PII encryption con Fernet + blind index para searchable lookup

- **Decisión**: DNI · identificador secundario · account number cifrados con Fernet AES-128 vía `EncryptedString` SQLAlchemy custom type · blind index SHA256 stored separately para uniqueness checks y exact-match queries sin desencriptar.
- **Alternativas evaluadas**: plaintext (fails compliance · breach catastrófico) · row-level encryption (no searching) · homomorphic encryption (too slow · over-engineering) · application-layer obfuscation (no cryptographically sound).
- **Por qué importa**: en plataforma de verificación documental, usuarios se buscan por DNI frecuentemente (deduplicación · matching documents to identity). Database-level encryption con Fernet es transparente a services pero previene exposición catastrófica en breach. Blind index permite "is DNI X already registered?" sin desencriptar la columna. INV-017 enforced: DNI no permite LIKE, usar `dni_hash` para exact match.

### ADR — OCR resilience pattern: atomic claim + watchdog scheduler

- **Decisión**: document upload transiciona a UPLOADED · OCR pickup usa `UPDATE documents SET status='processing_ocr' WHERE id=X AND status='uploaded' RETURNING id` (claim atómico). Watchdog APScheduler job polla cada 2 min documentos stuck · resetea a UPLOADED si `ocr_started_at > 5min` y `attempts < 3` · marca OCR_FAILED con nota si `attempts ≥ 3`.
- **Alternativas evaluadas**: queue-based con Celery/RabbitMQ (añade infrastructure complexity para low volume) · optimistic locking (slower para high concurrency) · background threads sin recovery (silent failures bajo carga).
- **Por qué importa**: en producción, OCR workers mueren (OOM bajo burst), timeouts ocurren, deploys mid-job dejan documentos en limbo. Claim atómico previene OCR duplicado en mismo file (race condition multi-worker). Watchdog rescata stuck docs y notifica admins tras N fallos · transforma silent failures en operator-actionable alerts — crítico para SLAs donde "documentos stuck" significa procesos bloqueados.

---

## Estado y madurez técnica

- **En producción** con workflow visual activo · múltiples perfiles configurables operativos.
- **Firma automática de documentos contractuales en producción**: la firma del usuario se coloca sola en el hueco correspondiente de plantillas de distinta longitud, anclada al texto del PDF.
- **13 ADRs versionadas** con plantilla fija (contexto · decisión · alternativas · consecuencias · plan rollout · plan rollback).
- **17 invariantes documentadas** (INV-001..INV-017) validables vía grep · cubren auth · FSM · datetime · PII · pool · per-profile rules · audit · sectorial dynamic rules · EXIF · MIME detection.
- **arc42 completo** documentado en `docs/architecture/arc42.md` (11 secciones) + C4 diagrams Mermaid (Context · Container · Component) en `docs/architecture/c4/`.
- **6 auditorías profundas internas** con score final **9.6/10** documentadas en `docs/AUDIT.md` (cobertura: security · performance · operability · DR · GDPR · architecture).
- **Suite de 1 200+ tests de backend** (conteo estático) sobre los paths críticos (FSM transitions · auth · subjects CRUD · documents · notifications · validation · admin · health) + harness E2E OCR que prueba múltiples perfiles paralelos contra instancia local del stack en docker compose en ~30s.
- **6 runbooks operativos** entregados al cliente (DEPLOY · monitoring · disaster-recovery · GDPR compliance · backup procedure · incident response).
- **Threat Model STRIDE** en `docs/security/threat-model.md` · 6 dimensiones cubiertas (Spoofing · Tampering · Repudiation · Information Disclosure · Denial of Service · Elevation of Privilege).
- **Pre-commit hooks** que enforce datetime tz-aware · PII masking · `dangerouslySetInnerHTML` prohibido · size limits (500 líneas/archivo · 50 líneas/función · 200 líneas/component React).

---

## Compliance y seguridad

- **PII encryption Fernet** transparente vía `EncryptedString` SQLAlchemy custom type · campos cifrados: `dni` · `secondary_national_id` · `account number` · si `ENCRYPTION_KEY=""` fallback a plaintext en dev.
- **Blind index SHA256** para exact-match sin desencriptar · `dni_hash = SHA256(ENCRYPTION_KEY + ":" + value)` unique index permite "is DNI X already registered?" queries.
- **PII masking** en todos los logs (`mask_email` · `mask_dni` · `mask_phone` · `mask_iban`) · INV-005 enforced.
- **JWT single-point decode** (INV-002) · rotación de secret toca 1 archivo.
- **CORS gated by APP_ENV** (INV-006) · dev origins solo si APP_ENV != production.
- **Rate limiting** en endpoints sensibles (5/min login · 3/min register · 10/min password reset).
- **Security Headers Middleware** (ASGI puro) · X-Frame-Options DENY · CSP strict · HSTS max-age=63072000 · Referrer-Policy strict-origin-when-cross-origin · Permissions-Policy con lista cerrada.
- **Audit log append-only** · 17 typed actions · query < 100 ms para reconstruir timeline de cualquier proceso.
- **RGPD compliance** · soft-delete con retención configurable · GDPR export endpoint · audit notifications de borrado.
- **Threat Model STRIDE** documentado con mitigations por categoría.
- **Pre-commit hooks** + CI gates: `ruff check` + `pytest -q` + datetime tz check + secrets scanner.

---

## Escala y operación

- **Disaster Recovery RTO 4-8h** probado en múltiples drills reales (documentado en `docs/guides/disaster-recovery.md`):
  - VPS provisioning + Docker install (~30 min)
  - Network setup overlay (~5 min)
  - Stack deploy + healthy (~50 min combined)
  - DB restore from backup (~15-60 min según tamaño)
  - Uploads restore (~10-30 min)
  - DNS propagation (0-60 min)
- **Backups automáticos diarios** (cron 03:00 UTC) · `pg_dump -Fc` a `backups-local/` con retención 7 días · tarball uploads con retención 7 días.
- **Monitoring**: UptimeRobot + Sentry (si SENTRY_DSN configurado) · `/health` + `/health/deps` endpoints · structured JSON logging en producción.
- **ErrorNotificationMiddleware** captura 5xx → email admin (rate-limited 600s) + `notify_background_exception` para errores fuera del HTTP cycle (threads daemon · APScheduler · BackgroundTasks).
- **Pool BD configurable** vía env (INV-010): `(pool_size + max_overflow) × num_workers ≤ 0.6 × max_connections_postgres`.
- **OCR concurrency limit** vía semáforo per-worker · ~1 Tesseract simultáneo per worker para evitar OOM (~400 MB pico).
- **Harness E2E local** ejecutable sin tocar prod · `docker compose -p X-test -f docker-compose.test.yml up -d` + múltiples perfiles paralelos contra stack local en ~30s.

---

## Donde se aplica este patrón

El patrón "**business process automation con captura documental multimodal + OCR resiliente + cross-validation + e-signature + notifications + export downstream**" es **horizontal a múltiples verticales B2B con procesos administrativos regulados por rol**:

- HR onboarding multi-perfil (empleados con documentación requerida diferente según función).
- KYC compliance financiero (verificación de identidad · domicilio · titularidad · listas de sanciones).
- Vendor due diligence procurement (suppliers · contratistas · subcontratistas).
- Contract intake legal (firma + verificación + cross-check de partes).
- Healthcare patient intake (consentimientos · seguros · historiales).
- Insurance claim processing (siniestros con evidencia fotográfica + documental).
- Real estate due diligence (titularidad · cargas · catastro).
- Education enrollment (matrículas con documentación obligatoria por tipo).
- Supplier onboarding multi-sectorial (proveedores con certificaciones específicas por sector).
- Servicios profesionales regulados (con documentación obligatoria por rol).
- Government contractor registration (con verificaciones de antecedentes).
- Asset management compliance (KYC + accreditation).

Los retos técnicos resueltos (OCR silent failures bajo concurrency · datetime tz invariant · DB pool runaway · background task errors invisibles · source-of-truth duplication · PDF preview detection) son **horizontales a cualquier sistema SaaS B2B con captura documental + workflow regulado en producción real**.

---

## Sistema operativo de ingeniería del autor

Este proyecto se desarrolló bajo el sistema operativo de ingeniería propio del autor, replicado cross-proyecto en múltiples proyectos del ecosistema:

- **Automation Engineering Protocol** — stage-gate horizontal de cambio: change-spec → guard layer → release train → rollback playbook.
- **Prompt Engineering Protocol** — diseño modular con JSON mode + schema validation + temperature determinística (aplicable a LLM pipelines complementarios).
- **Post-Development Verification Protocol** — 4 niveles (estática · integración · canarios E2E con datos sintéticos · observabilidad diaria).
- **Post-Development Gates** — 94 gates pre-merge / pre-deploy / post-deploy con checklist bloqueante.
- **Frozen Zones & Regression Prevention** — CONFIG vs HEALTH, auditoría holística periódica.

Cada decisión estructural se documenta como ADR versionada. Cada cambio significativo pasa por `verify-findings` adversarial. Engineering-playbook propio con **60+ archivos doctrinales cross-proyecto**. La documentación es activo de primera clase.

Protocolo de documentación detallado (arc42 + C4 + ADR + runbooks + postmortems) en [`docs/documentation-protocol.md`](docs/documentation-protocol.md).

*Detalles operativos del playbook y del entregable original bajo acuerdo de confidencialidad.*

---

## Contacto

**Kamil Slodki** — Valencia, España

- Email: `solutions.satdata@gmail.com`
- LinkedIn: [Kamil Slodki](https://www.linkedin.com/in/kamil-adrian-slodki/)
- Portfolio: [satdata-portfolio](https://github.com/KamilSlodki/satdata-portfolio)

Disponible para **founding / staff AI roles** (remote · full-time + equity) y **B2B consulting / fractional CTO engagements** (retainer · day-rate · proyectos cerrados). Para consultas técnicas concretas, briefings de proyecto o detalles de compensación, escribir directamente al email comercial.
