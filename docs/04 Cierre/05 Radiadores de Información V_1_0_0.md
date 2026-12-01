[← Volver al README Principal](../../README.md)

# Radiadores de Información (Information Radiators)

- **Proyecto:** PathSeek — Optimización de Rutas Sostenibles para UGEL Huancayo | **Marco Ágil Utilizado:** Scrum híbrido (sprints de 2 semanas sobre Jira Software Cloud) | **Versión:** 1.0.0
- **Código del documento:** DOC-041

---

- **1. Burndown Chart (Trabajo Restante):**

```mermaid
xychart-beta
    title "Burndown del backlog (SP restantes)"
    x-axis ["Inicio", "Sprint 1", "Sprint 2", "Sprint 3", "Sprint 4"]
    y-axis "SP restantes" 0 --> 100
    line "Restante real" [89, 71, 45, 14, 0]
    line "Línea ideal" [89, 66, 44, 22, 0]
```

— **Análisis de velocidad y tasa de finalización:** la curva real se mantuvo cerca de la línea ideal durante todo el proyecto y cerró exactamente en 0 SP restantes al final del Sprint 4 (89/89). La velocidad creció de 18 a 31 SP y se estabilizó en el cierre (14 SP remanentes), sin flake ni trabajo arrastrado entre sprints.

- **2. Burnup Chart (Trabajo Completado y Cambios de Alcance):**

```mermaid
xychart-beta
    title "Burnup del backlog (SP completados)"
    x-axis ["Inicio", "Sprint 1", "Sprint 2", "Sprint 3", "Sprint 4"]
    y-axis "Story Points" 0 --> 100
    line "Completados" [0, 18, 44, 75, 89]
    line "Alcance total" [89, 89, 89, 89, 89]
```

— **Análisis de crecimiento de alcance vs. trabajo aceptado:** el alcance total permaneció estable en 89 SP durante todo el proyecto (sin *scope creep*). El trabajo aceptado creció de forma sostenida y alcanzó el 100 % del backlog en el Sprint 4, coherente con la conformidad formal de UGEL Huancayo (RF-001 a RF-010 validados).

- **3. Task Board / Tablero Kanban:**

![Task Board](../02%20Planificaci%C3%B3n/imagenes/evidencia4_tablero_scrum.png)

> Captura real del tablero Scrum de Jira (evidencia 4 de la Fase 02): flujo `To Do → In Progress → In Review / QA → Done` con límites WIP de 3 y 2 en las columnas intermedias.

— **Análisis de flujo y cuellos de botella identificados:** el flujo se mantuvo estable durante los cuatro sprints; los cuellos de botella observados fueron la columna de revisión (QA) en el cierre del Sprint 3 y la concentración de carga en QA/DevOps durante el empaquetado del Sprint 4. Ambos se trataron: automatización CI/E2E en PRs y pushes, y la acción de mejora A-17/A-19 para institucionalizar alertas y auditorías automatizadas.

## 4. Mood Chart (Estado de Ánimo del Equipo)

Escala: 1 😟 · 2 🙁 · 3 😐 · 4 🙂 · 5 😀

| Integrante / Rol | Sprint 1 | Sprint 2 | Sprint 3 | Sprint Final (4) |
| --- | :---: | :---: | :---: | :---: |
| Project Manager | 😐 | 🙂 | 🙂 | 😀 |
| Software Architect | 🙂 | 🙂 | 🙂 | 😀 |
| Developer Junior Backend | 😐 | 🙂 | 🙂 | 😀 |
| Developer Junior Frontend | 😐 | 🙂 | 😐 | 🙂 |
| QA Engineer | 😐 | 🙂 | 😐 | 🙂 |
| UI/UX Designer | 🙂 | 🙂 | 🙂 | 😀 |

**Interpretación del clima laboral:** el Sprint 1 inició con tensión por la curva de aprendizaje y la configuración de entornos; el Sprint 2 marcó un pico de motivación con el despliegue en producción; el Sprint 3 mezcló la satisfacción de cerrar el alcance con la carga de la auditoría QA; el Sprint 4 (cierre) cerró en el clima más positivo del proyecto: conformidad formal del cliente, SUS "Excelente" y demostración fluida ante UGEL Huancayo. La concentración de carga final en QA/DevOps es la oportunidad de mejora identificada (cross-training E2E/GitHub Actions).

## 5. Tableros de Retrospectiva

- **Evidencia:** retrospectivas documentadas en `docs/03 Implementación/Sprint 1/04`, `Sprint 2/04`, `Sprint 3/15` y `Sprint 4/02`; el Sprint 4 consolidó las acciones SMART A-17 a A-20.

- **Lo que funcionó bien:** contrato de API definido antes de integrar; seguridad como enabler transversal (JWT + RBAC); arquitectura en capas consistente; despliegue continuo en producción desde el Sprint 2 y orquestación Dokploy; cultura de calidad (suites por módulo + E2E multi-navegador); migraciones versionadas y diseño idempotente offline; disciplina de documentación bidireccional. | **Oportunidades de mejora:** distribuir la carga de cierre entre QA/DevOps y desarrollo; automatizar la generación de DTOs desde OpenAPI; granularidad de PRs; transición de Scrum a Kanban para soporte; monitorización proactiva de uptime; auditoría de accesibilidad automatizada en CI. | **Acciones implementadas:** A-01 a A-16 cumplidas durante los Sprints 1–3 (Flyway, CI, transferencia de conocimiento, evidencias Jira, re-optimización, PDF, campo, despliegue, validaciones); A-17 a A-20 (alertas de uptime, openapi-generator, axe-playwright en CI y taller de transferencia a TI de UGEL) con plazos 2026-11-20 a 2026-11-28.

---

## Control de versiones

| Versión | Fecha | Descripción | Responsable |
| --- | --- | --- | --- |
| V_1_0_0 | 2026-11-16 | Creación inicial: radiadores de información con datos reales de los cuatro sprints (Fase 04: Cierre). | Equipo PIPRE |

## Referencia

- **Retrospectivas:** `docs/03 Implementación/Sprint 1/04`, `Sprint 2/04`, `Sprint 3/15` y `Sprint 4/02`.
- **Evidencia de Jira:** `docs/02 Planificación/02 Artefactos Jira V_1_1_0.md` (imágenes 1–5).
- **Tableros cuantitativos:** `04 Tableros de Control - Híbridos V_1_0_0.md`.
