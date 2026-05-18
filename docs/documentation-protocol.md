# Protocolo de documentación

Este proyecto se desarrolló bajo el protocolo de documentación propio del autor, replicado cross-proyecto en múltiples proyectos del ecosistema. **La documentación es activo de primera clase, no afterthought.**

> Este case-study es **anonimizado**. La identidad del cliente, sector específico, ubicaciones geográficas, nombres de empresas asociadas downstream, terminología regulatoria sectorial específica, identificadores de shared drive y volúmenes absolutos del negocio del cliente se omiten. El protocolo descrito es el mismo aplicado al proyecto real entregado bajo acuerdo de confidencialidad.

---

## 5 capas documentales

### 1. arc42 — Marco de arquitectura del software

Marco estandarizado de 12 secciones (introducción + objetivos · restricciones · contexto · estrategia de solución · vista de bloques · vista de runtime · vista de despliegue · conceptos cross-cutting · decisiones arquitectónicas · requisitos de calidad · riesgos · glosario).

**En este repo (versión pública anonimizada):**
- Resumen sistémico del producto, contexto comercial y restricciones en el README (secciones *Sobre este case-study* + *El problema*).
- Estrategia de solución y vista de bloques en *La solución arquitectónica* (8 capas).
- Vista de runtime detallada en *Workflows principales* (3 sequence diagrams: captura + OCR + cross-validation async · forms + e-signature + FSM · validación admin + export downstream).
- Vista de despliegue resumida en *Estado y madurez técnica* + *Escala y operación*.
- Conceptos cross-cutting: PII encryption · audit log · error notification.
- Resto vive en el entregable original bajo NDA (`docs/architecture/arc42.md` completo con 11 secciones + diagramas C4 detallados).

### 2. C4 — Modelo visual de arquitectura

Notación Simon Brown: Context · Container · Component · Code. Diagramas embebidos como **Mermaid** para render nativo en GitHub.

**En este repo:**
- [`assets/diagrams/c4-context.mmd`](../assets/diagrams/c4-context.mmd) — diagrama Context (3 actores + plataforma + 6 sistemas externos).
- [`assets/diagrams/c4-container.mmd`](../assets/diagrams/c4-container.mmd) — diagrama Container (9 tiers internos: Capture · OCR Pipeline · Cross-Validation · Forms + e-Signature · FSM Workflow · PII Persistence · Notifications · Export + Downstream · Cross-cutting + sistemas externos).
- Component + Code permanecen en repo privado por superficie técnica sensible (lógica específica de prompts/parsing OCR por tipo de documento sectorial, mapeos específicos del schema, integraciones con sistema downstream del cliente).

### 3. ADR — Architecture Decision Records

Cada decisión estructural del proyecto real se documentó como ADR versionada con plantilla fija:

```
Contexto      → qué problema / qué tensión
Decisión      → qué se eligió
Alternativas  → qué más se evaluó y por qué se descartó
Consecuencias → trade-offs aceptados (positivos y negativos)
Plan rollout  → cómo se materializa
Plan rollback → cómo se revierte si rompe algo
```

**11 ADRs versionadas** en el entregable original. Permanecen bajo NDA. Este case-study cita en el README **5 ADRs representativas** anonimizadas que demuestran criterio técnico (single-point JWT decode · FSM centralizado role-projected · append-only audit log · PII encryption Fernet + blind index · OCR resilience claim+watchdog).

Complementariamente, **17 invariantes documentadas** (INV-001..INV-017) validables vía grep cubren auth · FSM · datetime · PII · pool BD · per-profile rules · audit · sectorial dynamic rules · EXIF · MIME detection.

### 4. Runbooks operativos

**6 runbooks** entregados al cliente bajo NDA:

- **DEPLOY runbook** (`docs/guides/deployment.md`): despliegue paso a paso · checklist pre-deploy · rollback procedure.
- **Disaster Recovery runbook** (`docs/guides/disaster-recovery.md`): rebuild VPS desde cero · RTO 4-8h documentado · probado en múltiples drills reales.
- **Monitoring runbook** (`docs/guides/monitoring.md`): UptimeRobot + Sentry · runbook de incidentes · alertas + troubleshooting por componente.
- **GDPR compliance runbook**: borrado de usuario · export de datos · soft-delete con retención configurable · audit notifications.
- **Backup procedure runbook**: cron daily 03:00 UTC · pg_dump + uploads tarball · retención 7 días · verificación de integridad.
- **Incident response runbook**: clasificación severidad · escalation path · postmortem template · timeline reconstruction desde audit log.

Cada uno con cabecera fija: disparadores · precondiciones · severidad · owner · pasos numerados · verificación final.

### 5. Postmortems formales

Cada incidente productivo cierra con postmortem versionado: cronología · causa raíz (5 whys) · acción correctiva (que escala a ADR si aplica) · métrica observable para prevenir recurrencia. Los aprendizajes transferibles (no específicos del cliente) alimentan el `engineering-playbook` cross-proyecto del autor.

**Patrones de retos técnicos resueltos** documentados como case-study generalizable en la sección "Retos técnicos resueltos" del README (6 retos con estructura Síntoma / Causa raíz / Fix / Lección).

---

## Disciplina cross-proyecto

- **Engineering-playbook propio** con 60+ archivos doctrinales cross-proyecto, evolucionados iterativamente desde incidentes reales (no copy-paste de buenas prácticas genéricas).
- **`verify-findings` adversarial**: cualquier auditoría / hallazgo pasa por un segundo agente independiente antes de cerrar. Ratio de ruido objetivo < 15 %.
- **Convenciones**: español como idioma de trabajo · sin emojis decorativos · tono operativo y directo · "lo que no aporta evidencia, fuera".
- **6 auditorías profundas internas** con score final 9.6/10 (cobertura: security · performance · operability · DR · GDPR · architecture).
- **17 invariantes validables vía grep** como complemento a las ADRs · INV-001..INV-017 cubren todo el codebase.
- **Pre-commit hooks** que enforce datetime tz-aware · PII masking · `dangerouslySetInnerHTML` prohibido · size limits (500 líneas/archivo · 50 líneas/función · 200 líneas/component React).
- **Threat Model STRIDE** como artefacto operacional, no checklist académico.

---

*Detalles operativos completos del playbook y del entregable original bajo acuerdo de confidencialidad.*
