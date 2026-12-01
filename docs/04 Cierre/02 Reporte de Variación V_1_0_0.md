[← Volver al README Principal](../../README.md)

# Reporte de Variación (Variance Report)

- **Proyecto:** PathSeek — Optimización de Rutas Sostenibles para UGEL Huancayo | **Periodo Reportado:** Sprint 4 y cierre (2026-10-24 a 2026-11-16) | **Fecha de Corte:** 2026-11-16 | **Versión:** 1.0.0
- **Código del documento:** DOC-038

---

## 1. Variación de Cronograma

| Métrica / Aspecto | Detalle |
| --- | --- |
| **Resultados Planificados** | 14 SP remanentes del backlog en el Sprint 4 (EN-005, EN-006, EN-007, EN-009 y QA-E2E) con cierre el 2026-11-16; demostración final y acta de conformidad; hitos H-05 y H-06 del acta en semana 14 (2026-11-28). |
| **Resultados Reales** | 14/14 SP completados (89/89 acumulados). Demostración ante UGEL Huancayo el 2026-11-14 con conformidad APROBADO SIN RESERVAS CRÍTICAS; cierre documental el 2026-11-16, **12 días antes** de la fecha del acta. |
| **Variación Obtenida** | SV = 0 frente al plan comprometido (SPI = 1.00 en los cuatro sprints); variación positiva de +12 días frente a la línea temporal del acta. |
| **Causa Raíz** | Velocidad consolidada del equipo (18 → 26 → 31 → 14 SP) y criterio de priorización del MVP aplicado desde el Sprint 1; las validaciones externas se incorporaron al sprint de cierre en lugar de quedar postergadas. |
| **Respuesta Planificada** | Sin acciones correctivas de cronograma: el proyecto cierra sin desviaciones negativas. Las tareas remanentes (A-17 a A-20) son de estabilización y transferencia, gestionadas en la etapa de mantenimiento. |

## 2. Variación de Costo

| Métrica / Aspecto | Detalle |
| --- | --- |
| **Resultados Planificados** | Sprint 4: S/ 4,657 (14/89 del BAC de S/ 29,663). Acumulado planificado al cierre: S/ 29,663 (100 % del backlog). |
| **Resultados Reales** | Sprint 4: S/ 4,305 (RRHH de validación/E2E/usabilidad ≈ S/ 4,214 + infraestructura y monitoreo S/ 91). Acumulado real: **S/ 26,361** (RRHH S/ 26,090 + infraestructura S/ 271 + licencias S/ 0). |
| **Variación Obtenida** | CV del periodo: +S/ 352 (CPI 1.08). CV acumulado: **+S/ 3,302 (CPI 1.13)**: el proyecto cerró 11.1 % por debajo del costo planificado. |
| **Causa Raíz** | Infraestructura real muy inferior a la planificada: la VPS única con Dokploy (≈ S/ 271 en el proyecto) sustituyó el plan AWS RDS + Redis + monitoreo (S/ 2,125); todas las herramientas en plan gratuito (S/ 0). Las horas reales superaron la estimación en 5.9 % (curva de aprendizaje, ajustes OSRM/UIUX, corrección de defectos y auditorías de cierre), ampliamente compensadas por la economía de infraestructura. |
| **Respuesta Planificada** | Mantener la arquitectura de despliegue actual en la etapa de soporte; cotizar los servicios post-MVP (tráfico en vivo, iOS, teselas satelitales) antes de comprometerlos. La reserva de S/ 3,178 se mantiene íntegra. |

## 3. Variación de Calidad

| Métrica / Aspecto | Detalle |
| --- | --- |
| **Resultados Planificados (Métricas/Criterios)** | DoD por historia; suites ≥ 120 backend y ≥ 288 frontend; `flutter analyze` sin incidencias; WCAG 2.2 AA (EN-006); usabilidad validada en campo (EN-007); SLAs ≤ 45 s generación y ≤ 30 s re-optimización; p95 < 1200 ms (EN-005). |
| **Resultados Reales (Defectos/Pruebas)** | 121 pruebas backend y 292 frontend aprobadas + suite E2E Playwright 100 % en Chromium, Firefox y WebKit; analyze 0; JaCoCo 92.41 % líneas / 69.73 % ramas; contraste 4.5:1 y navegación por teclado verificados (WCAG 2.2 AA); **SUS 81.67 "Excelente" (n = 6, percentil 92)**; generación en vivo < 28 s y p95 < 1200 ms; reducción estimada 16.4 % distancia y 11.2 % CO₂ en la demo final. |
| **Variación Obtenida** | Positiva: se superaron las metas planificadas de pruebas y usabilidad y se verificaron los SLAs en producción. Sin defectos críticos abiertos; los 4 defectos del Sprint 3 quedaron corregidos y regresados. |
| **Causa Raíz** | Cultura de calidad integral (suites por módulo desde el inicio, CI por componente y auditoría QA), estabilización E2E con selectores semánticos de Playwright y ajustes de UI/UX guiados por la evaluación SUS de campo. |
| **Respuesta Planificada** | Institucionalizar la calidad en el mantenimiento: A-19 integra `@axe-core/playwright` al pipeline y A-18 automatiza la generación de DTOs para eliminar divergencias de contrato; el soporte se gestionará con Kanban y SLAs. |

---

## Control de versiones

| Versión | Fecha | Descripción | Responsable |
| --- | --- | --- | --- |
| V_1_0_0 | 2026-11-16 | Creación inicial: análisis de variaciones de cronograma, costo y calidad al cierre del Sprint 4 (Fase 04: Cierre). | Equipo PIPRE |

## Referencia

- **EVM detallado:** `03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md`.
- **Presupuesto:** `docs/02 Planificación/04 Presupuesto del proyecto V_1_0_0.md` (DOC-017).
- **Calidad del cierre:** `docs/03 Implementación/Sprint 4/01 Revisión del Sprint V_1_0_0.md` y `04 Usabilidad V_1_0_0.md`.
