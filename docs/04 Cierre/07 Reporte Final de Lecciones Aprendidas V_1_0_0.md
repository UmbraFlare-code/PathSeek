[← Volver al README Principal](../../README.md)

# Reporte Final de Lecciones Aprendidas (Final Lessons Learned Report)

- **Proyecto:** PathSeek — Optimización de Rutas Sostenibles para UGEL Huancayo | **Fecha de Reunión de Cierre:** 2026-11-15 (retrospectiva del Sprint 4) | **Versión:** 1.0.0
- **Código del documento:** DOC-043

---

## 1. Matriz Consolidada de Aprendizajes

| Categoría de Gestión | Prácticas Efectivas (Qué mantener) | Oportunidades de Mejora (Qué evitar/ajustar) | Recomendación para Futuros Equipos |
| --- | --- | --- | --- |
| **Desempeño del Equipo** (Dinámica ágil y general) | Dailies cortas con revisión del tablero; pair programming para adoptar Flutter; roles definidos con arquitecto concentrando decisiones técnicas; velocidad consolidada (18 → 26 → 31 → 14 SP) | La carga de los días de cierre se concentró en QA y DevOps (E2E y empaquetado); el conocimiento de infraestructura y de Playwright quedó en pocas personas | Rotar responsabilidades transversales (infra, E2E, GitHub Actions) cada sprint; programar cross-training antes del sprint de cierre |
| **Evolución y Control del Alcance** (Predictivo vs. Adaptativo) | Backlog estable en 89 SP sin scope creep; priorización continua con el Product Owner; criterios de aceptación por historia y DoD institucional | Los pendientes post-MVP (tráfico en vivo, iOS, teselas) se definieron recién al cierre; conviene clasificarlos desde la planificación | Registrar desde el inicio una sección "deuda evolutiva v2.0" con dueño y criterio de activación; decidir el tráfico real con el patrocinador antes del cierre |
| **Desempeño e Integración del Cronograma Híbrido** | Hitos del acta como marco + sprints de 2 semanas como motor; SPI = 1.00 en los cuatro sprints; cierre 12 días antes del hito del acta | La estimación inicial no contempló la configuración de entornos; las validaciones externas estuvieron a punto de quedar fuera del cronograma | Incluir buffer explícito de entorno en la checklist de planificación y agendar validaciones externas desde el Sprint 2 |
| **Gestión del Presupuesto y Costos** | CPI favorable (1.13) con VPS/Dokploy única y herramientas gratuitas; reserva de contingencia intacta; registro de horas reales por rol | El plan OPEX asumió servicios gestionados (RDS/Redis) innecesarios para la escala real; el costo del tráfico en vivo quedó sin dueño presupuestal | Dimensionar infraestructura desde la arquitectura real; asignar dueño de costo a cada servicio externo antes de prometerlo |
| **Técnicas de Estimación** (Velocidad, duración, recursos) | Story Points Fibonacci calibrados por velocidad real; estimaciones de horas por rol cercanas (±8 %) | Las primeras estimaciones subestimaron la curva de aprendizaje del stack y la deuda de BD | Estimar con datos históricos del propio equipo desde el Sprint 2; revisar velocidad en retrospectiva, no en planificación |
| **Procesos de Aseguramiento de Calidad** | Suites por módulo (121 backend + 292 frontend), E2E Playwright multi-navegador (100 %), analyze 0, JaCoCo 92.41 % líneas, CI por componente y auditorías WCAG/SUS | La generación manual de DTOs causó divergencias de contrato en dos ocasiones; la accesibilidad no estaba automatizada en CI | Automatizar clientes desde OpenAPI (A-18) e integrar axe-playwright al pipeline (A-19); medir cobertura y p95 como parte del DoD |
| **Involucramiento de Interesados (Stakeholders)** | Revisión formal con el supervisor al cierre de cada sprint; demo final ante UGEL con acta de conformidad APROBADO SIN RESERVAS CRÍTICAS; evaluación SUS con usuarios reales (n = 6) | La comunicación con áreas operativas dependió de reuniones formales quincenales; faltó canal asíncrono para validar restricciones de circulación | Establecer canal asíncrono directo con logística y validar usuarios reales desde el Sprint 2; documentar conformidades por escrito |
| **Gestión de Riesgos, Incidentes e Impedimentos** | Matriz cuantitativa P × I (RSK-01 a RSK-10) con dueño y respuesta; impedimentos registrados y cerrados con verificación (IMP-01 a IMP-10); incidente de OOM resuelto con dimensionamiento JVM | Dos riesgos altos (RSK-03/RSK-07) concentraron la atención; el riesgo de tráfico (RSK-04) se materializó sin dueño comercial | Revisar la matriz en cada revisión de sprint; para cada riesgo materializado documentar impacto real y decisión del patrocinador |

## 2. Conclusiones de la Retrospectiva de Cierre

El proyecto valida que el híbrido "hitos predictivos + sprints adaptativos" funciona cuando los hitos fijan el *qué* y los sprints gobiernan el *cómo*: PathSeek cerró el 100 % del backlog (89/89 SP) con SPI = 1.00, un 11.1 % de ahorro de costo (CPI = 1.13), conformidad formal de UGEL Huancayo y usabilidad calificada como Excelente (SUS 81.67). Las lecciones transversales del ciclo completo son: (1) invertir en entorno y contratos de API desde el día uno, (2) no declarar Done lo que no se ejecutó — las validaciones externas se completaron con evidencia en el Sprint 4, (3) la calidad como enabler (pruebas desde el primer sprint, E2E multi-navegador y auditorías automatizadas) evitó regresiones en el cierre, y (4) dimensionar la infraestructura desde la arquitectura real, no desde supuestos de nube. Para la etapa de mantenimiento se recomienda migrar a Kanban con SLAs, institucionalizar las acciones A-17 a A-20 (alertas de uptime, generación de DTOs, axe-playwright en CI y transferencia tecnológica a TI de UGEL) y gobernar la deuda evolutiva v2.0 (tráfico municipal en vivo, iOS y teselas satelitales) con un backlog explícito.

---

## Control de versiones

| Versión | Fecha | Descripción | Responsable |
| --- | --- | --- | --- |
| V_1_0_0 | 2026-11-16 | Creación inicial: compilación analítica de aprendizajes de los cuatro sprints y la reunión de cierre (Fase 04: Cierre). | Equipo PIPRE |

## Referencia

- **Retrospectivas:** `docs/03 Implementación/Sprint 1/04`, `Sprint 2/04`, `Sprint 3/15` y `Sprint 4/02`.
- **Impedimentos:** `docs/03 Implementación/Sprint 1/02`, `Sprint 2/02` y `Sprint 3/16`.
- **Riesgos:** `docs/02 Planificación/03 Registro de riesgos V_1_0_0.md`.
