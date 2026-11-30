[← Volver al README Principal](../../README.md)

# Reporte de Estado del Proyecto (Status Report)

- **Proyecto:** PathSeek — Optimización de Rutas Sostenibles para UGEL Huancayo
- **Fecha de Corte:** 2026-11-16 (cierre del Sprint 4 — Inspección 5)
- **Versión:** 1.0.0
- **Código del documento:** DOC-037
- **Elaborado por:** Equipo PIPRE · Project Manager: Francis Maxuel Urquizo Ore

---

## 1. Información de Alcance

- **Logros completados:** cierre total del backlog en el Sprint 4: **89/89 Story Points (100 %)**. Se completaron EN-005 (escalabilidad, p95 < 1200 ms), EN-006 (accesibilidad WCAG 2.2 AA), EN-007 (modo conductor con evaluación de campo SUS 81.67), EN-009 (OpenAPI 3.0, manuales y cierre) y la suite E2E de Playwright (Chromium, Firefox y WebKit con 100 % de éxito). En la demostración final (2026-11-14) se generaron rutas en vivo en menos de 28 segundos con una reducción estimada del 16.4 % de distancia y 11.2 % de emisiones de CO₂, y se suscribió el **acta de conformidad con dictamen APROBADO SIN RESERVAS CRÍTICAS**, validando RF-001 a RF-010.
- **Cambios al alcance (adiciones, eliminaciones o modificaciones):** sin adiciones durante el cierre. Los pendientes post-MVP quedan registrados como deuda evolutiva y no como alcance del proyecto: integración de tráfico municipal en tiempo real (versión 2.0), compilación nativa iOS (requiere certificados Apple Developer de la institución) y capas satelitales offline de alta resolución para zonas rurales.
- **Información de calidad (defectos o incidentes detectados):** sin defectos críticos abiertos al corte. 121 pruebas backend y 292 frontend aprobadas, suite E2E Playwright en verde en los tres navegadores, `flutter analyze` sin incidencias, JaCoCo 92.41 % de líneas y 69.73 % de ramas (corte QA). Los 4 defectos funcionales detectados en la revisión del Sprint 3 (avisos, sync offline, parseo de re-optimización y stubs de pruebas) quedaron corregidos y cubiertos por las suites.

## 2. Información de Cronograma

- **Actividades/Hitos planificados pero no completados:** ninguno. Los 6 hitos del acta quedaron cubiertos; el hito H-05 (MVP completo) cerró el 2026-11-16 con el 100 % del backlog y el H-06 (presentación y cierre) se materializó en la demostración del 2026-11-14 ante los stakeholders de UGEL Huancayo.
- **Causa raíz de las desviaciones:** no hay desviaciones negativas: SPI = 1.00 en los cuatro sprints. El adelanto frente a la línea temporal del acta (H-04 y H-05 cubiertos antes de lo previsto) proviene de la velocidad estabilizada del equipo (18 → 26 → 31 → 14 SP) y de la priorización del núcleo MVP.
- **Impacto en próximos hitos o en la ruta crítica:** nulo; el proyecto cierra sin trabajo pendiente de desarrollo. El mantenimiento evolutivo post-MVP se gestionará con Kanban y SLAs definidos.
- **Acciones correctivas o preventivas planificadas:** acciones SMART A-17 (alertas de uptime), A-18 (generación automática de DTOs con openapi-generator), A-19 (auditoría axe-core/Playwright en CI) y A-20 (taller de transferencia tecnológica a TI de UGEL), con plazos entre el 2026-11-20 y el 2026-11-28.

## 3. Información de Costos

- **Fondos ejecutados en este periodo:** S/ 4,305 en el Sprint 4 (horas de validación, E2E, usabilidad y documentación: S/ 4,214 de RRHH + S/ 91 de infraestructura y monitoreo). Acumulado del proyecto: **S/ 26,361** frente al presupuesto estimado de S/ 29,663 (88.9 %).
- **Causa raíz de la variación (mano de obra, materiales o estimaciones):** variación **favorable**: la infraestructura real (VPS con Dokploy, única instancia, ≈ S/ 271 en todo el proyecto) sustituyó el plan OPEX de S/ 2,125 (RDS + Redis + monitoreo) y el licenciamiento fue S/ 0. Las horas reales cerraron +5.9 % sobre la estimación de RRHH por las tareas de validación y auditoría del cierre.
- **Impacto en el presupuesto general o reserva de contingencia:** impacto positivo: la reserva de S/ 3,178 permanece **íntegra** y no se requirió su uso. El costo real quedó 11.1 % por debajo del BAC (CPI 1.13).
- **Acciones correctivas o preventivas planificadas:** mantener la arquitectura actual de despliegue (Dokploy) durante el soporte; las mejoras post-MVP (tráfico en vivo, iOS, teselas satelitales) se cotizarán en la etapa de mantenimiento antes de comprometer presupuesto.

## 4. Proyección (Look Ahead)

- **Logros/Entregables planificados para el próximo periodo:** transición al modelo de mantenimiento (Kanban), acciones A-17 a A-20 (alertas, generación de DTOs, auditoría de accesibilidad en CI y transferencia tecnológica a TI de UGEL), video institucional de 5 minutos (elevator pitch + demo funcional) a cargo del equipo y operación continua de la plataforma en producción.
- **Costos planificados para el próximo periodo:** costo operativo anual estimado post-MVP de S/ 120,000 según el acta (mantenimiento, soporte e infraestructura); no se prevé consumo de la reserva del proyecto.

## 5. Riesgos, Incidentes y Comentarios

- **Nuevos riesgos identificados:** los 10 riesgos de la matriz RSK quedan cerrados o controlados; el riesgo relevante para la etapa siguiente es la dependencia de un proveedor de tráfico municipal para la congestión por tramo (versión 2.0) y la obsolescencia de dependencias del stack.
- **Nuevos incidentes (Issues) surgidos:** ninguno bloqueante en el Sprint 4; los ajustes por OOM del JVM (`-Xmx512m`) y el balance de recursos de PostgreSQL/PostGIS en Dokploy se resolvieron durante la estabilización del despliegue.
- **Comentarios relevantes:** el proyecto cierra con el 100 % del backlog entregado y verificado (SPI = 1.00), costo real 11.1 % por debajo de lo planificado (CPI = 1.13), conformidad formal de UGEL Huancayo y usabilidad calificada como Excelente (SUS 81.67, percentil 92). Los únicos elementos abiertos son evolutivos y están clasificados como post-MVP.

---

## Control de versiones

| Versión | Fecha | Descripción | Responsable |
| --- | --- | --- | --- |
| V_1_0_0 | 2026-11-16 | Creación inicial: reporte de estado al cierre del proyecto, corte Sprint 4 — Inspección 5 (Fase 04: Cierre). | Equipo PIPRE |

## Referencia

- **Línea base:** `docs/01 Inicio/02. Acta de constitución V_1_0_0.md`, `docs/02 Planificación/03 Registro de riesgos V_1_0_0.md` y `docs/02 Planificación/04 Presupuesto del proyecto V_1_0_0.md`.
- **Cierre Sprint 4:** `docs/03 Implementación/Sprint 4/01 Revisión del Sprint V_1_0_0.md`.
- **EVM:** `03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md`.
