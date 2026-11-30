[← Volver al README Principal](../../README.md)

# Reporte Final del Proyecto (Final Project Report)

- **Proyecto:** PathSeek — Optimización de Rutas Sostenibles para UGEL Huancayo | **Fecha de Cierre:** 2026-11-16 | **Versión:** 1.0.0
- **Código del documento:** DOC-042

---

## 1. Descripción General del Proyecto

PathSeek es una plataforma web (y APK Android) de optimización de rutas de distribución de última milla para UGEL Huancayo, alineada al Acta de Constitución (DOC-002): 14 semanas, enfoque híbrido con dominancia ágil (Scrum de 2 semanas + hitos predictivos), presupuesto máximo aprobado de S/ 500,000 y objetivos de reducir 15 % la distancia y 10 % las emisiones de CO₂ frente a una planificación secuencial. El proyecto se ejecutó en 4 sprints y cerró con el **100 % del backlog (89/89 SP)**, despliegue en producción orquestado con Dokploy (`https://169.58.74.99`), tres flujos de CI/CD operativos, suite E2E multi-navegador y conformidad formal del cliente.

## 2. Resumen de Desempeño

- **2.1 Alcance (Predictivo y Adaptativo):** Objetivos y criterios de éxito: O-01 a O-07 del acta (CRUD logístico, generación en ≤ 45 s para 150/15, mapa interactivo, indicadores de sostenibilidad, PDF, re-optimización en ≤ 30 s y ≥ 70 % de RF-01 a RF-07). | Evidencia de cumplimiento: todos los objetivos cumplidos y verificados; la demostración final generó rutas en vivo en menos de 28 segundos con **−16.4 % de distancia y −11.2 % de emisiones de CO₂** (superando las metas del 15 % y 10 %); RF-001 a RF-010 validados en el acta de conformidad. | Variaciones, causas y su impacto: el alcance no varió durante el proyecto (89 SP estables); los elementos diferidos (tráfico en vivo, iOS, teselas satelitales) se clasificaron como deuda evolutiva post-MVP sin impacto en la conformidad.

- **2.2 Calidad:** Requisitos y criterios de aceptación: DoD por historia + RNF (rendimiento ≤ 45 s/≤ 30 s, disponibilidad 99.5 %, OWASP Top 10, Ley N.° 29733, WCAG 2.2 AA, ISO 25010). | Resultados de verificación y validación: 121 pruebas backend y 292 frontend aprobadas; suite E2E Playwright con 100 % de éxito en Chromium, Firefox y WebKit; `flutter analyze` sin incidencias; JaCoCo 92.41 % líneas / 69.73 % ramas; contraste 4.5:1 y navegación por teclado verificados (WCAG 2.2 AA); **SUS 81.67 "Excelente" (n = 6, percentil 92)**; p95 < 1200 ms en producción. | Requisitos eximidos o variaciones: ninguno eximido. Las validaciones que quedaron pendientes al corte del Sprint 3 (WCAG, campo y p95) se completaron y evidenciaron en el Sprint 4 (EN-006, EN-007 y EN-005).

### 2.3 Cronograma

| Hito / Entrega | Enfoque | Fecha Planificada | Fecha Real | Variación / Impacto |
| --- | :---: | :---: | :---: | --- |
| H-01/H-02: Requerimientos y diseño BD/mockups | Predictivo | 2026-09-12 | 2026-09-07 | +5 días (adelanto); base documental lista antes de la ejecución |
| H-03: Núcleo funcional operativo | Híbrido | 2026-10-10 | 2026-10-09 | +1 día (adelanto); CRUD + seguridad + motor y despliegue en producción |
| H-04: Visualización y dashboard | Adaptativo | 2026-11-07 | 2026-10-09 | ~4 semanas (adelanto); mapa OSRM, dashboard y reportes desde el Sprint 2 |
| H-05: MVP completo y optimizado | Híbrido | 2026-11-28 | 2026-11-16 | +12 días (adelanto); 89/89 SP con conformidad formal de UGEL Huancayo |
| H-06: Presentación y cierre | Predictivo | 2026-11-28 | 2026-11-14 | +14 días (adelanto); demostración final ante stakeholders con acta APROBADO SIN RESERVAS CRÍTICAS |

- **2.4 Costo:** Presupuesto aprobado (y rango de tolerancia): S/ 29,663 de presupuesto indicativo de desarrollo (DOC-017), con techo del acta de S/ 500,000 y reserva de contingencia de S/ 3,178. | Costo final real del proyecto: **S/ 26,361** (RRHH S/ 26,090 + infraestructura S/ 271 + licencias S/ 0). | Análisis de variaciones e impacto: CV = +S/ 3,302 (CPI 1.13) por infraestructura VPS/Dokploy única y licencias gratuitas; la reserva quedó íntegra y el costo real representó el 88.9 % del BAC.

## 3. Resumen de Riesgos, Incidentes e Impedimentos

| ID / Descripción | Tipo (Riesgo/Incidente/Impedimento) | Impacto Real | Respuesta Aplicada |
| --- | :---: | --- | --- |
| RSK-03 Complejidad del algoritmo | Riesgo (Alto) | Controlado | Metaheurística SA incremental (EN-001/EN-002) con SLA verificado en producción (< 28 s) |
| RSK-07 Rendimiento del algoritmo | Riesgo (Alto) | Cerrado | Benchmarks y p95 < 1200 ms verificados en el Sprint 4 (EN-005) |
| RSK-04 Datos de tráfico incompletos | Riesgo (Medio) | Materializado y acotado | Escenario degradado documentado; tráfico municipal en vivo planificado para v2.0 |
| RSK-05 Integración con APIs externas de mapas | Riesgo (Medio) | Controlado | OSRM/OpenStreetMap con fallback verificado (Sprint 3) |
| RSK-06 Retrasos en iteraciones | Riesgo (Medio) | No ocurrió | Priorización con Product Owner; SPI = 1.00 en los cuatro sprints |
| RSK-08 Adopción de conductores | Riesgo (Bajo) | Cerrado favorable | Evaluación de campo con SUS 81.67 (EN-007) |
| RSK-09 Cambios de requerimientos (stack Node → Java) | Riesgo (Medio) | Gestionado | Control de cambios con versionado documental |
| IMP-01 a IMP-10 (configuración, deuda BD, CI, Docker, tests, cliente_id) | Impedimentos | Bajo; todos resueltos/acotados | Registrados y verificados en los registros de impedimentos de cada sprint |
| OOM del JVM y balance de PostgreSQL/PostGIS en el VPS | Incidente | Bajo (durante estabilización) | Dimensionamiento `-Xmx512m` y límites de recursos en Dokploy |

## 4. Evaluación del Éxito y Cierre

- **Satisfacción de los interesados (Stakeholders):** los representantes de UGEL Huancayo y el comité evaluador (supervisor académico Ing. Daniel Gamarra) suscribieron el **acta de conformidad con dictamen APROBADO SIN RESERVAS CRÍTICAS**, destacando la fluidez del mapa interactivo y la claridad de la hoja de ruta para conductores. La usabilidad cuantitativa alcanzó 81.67/100 (Grado A, percentil 92).
- **Satisfacción y reconocimiento del equipo:** el mood chart de cierre refleja el clima más positivo del proyecto (😀 en los roles clave); se reconocen el par de desarrollo, la auditoría QA y la estabilización DevOps del cierre. Queda como acción la distribución de carga en días de cierre (cross-training en E2E y GitHub Actions).
- **Transición operativa y cierre administrativo:** repositorio con historial íntegro y rama de cierre `main`; 7 documentos de cierre en `docs/04 Cierre`; video a cargo del equipo (`docs/05 Video proyecto`); guía de despliegue y manuales de usuario/administrador actualizados; acciones SMART A-17 a A-20 con dueño y plazo para la etapa de mantenimiento. El proyecto se declara cerrado administrativamente al 2026-11-16.

---

## Control de versiones

| Versión | Fecha | Descripción | Responsable |
| --- | --- | --- | --- |
| V_1_0_0 | 2026-11-16 | Creación inicial: reporte final del proyecto al cierre del Sprint 4 (Fase 04: Cierre). | Equipo PIPRE |

## Referencia

- **Acta de constitución:** `docs/01 Inicio/02. Acta de constitución V_1_0_0.md`.
- **Presupuesto y riesgos:** `docs/02 Planificación/03 Registro de riesgos V_1_0_0.md` y `04 Presupuesto del proyecto V_1_0_0.md`.
- **Estado y variaciones:** `01 Reporte de Estado V_1_0_0.md`, `02 Reporte de Variación V_1_0_0.md` y `03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md`.
