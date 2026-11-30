# PathSeek

**Optimizador de Rutas Sostenibles para UGEL Huancayo**

[![CI Pipeline](https://github.com/UmbraFlare-code/PathSeek/actions/workflows/ci.yml/badge.svg)](https://github.com/UmbraFlare-code/PathSeek/actions/workflows/ci.yml)
[![Tests Suite](https://github.com/UmbraFlare-code/PathSeek/actions/workflows/tests.yml/badge.svg)](https://github.com/UmbraFlare-code/PathSeek/actions/workflows/tests.yml)
[![Deploy to Production](https://github.com/UmbraFlare-code/PathSeek/actions/workflows/deploy-production.yml/badge.svg)](https://github.com/UmbraFlare-code/PathSeek/actions/workflows/deploy-production.yml)

Para ejecutar el sistema, consulta la [guía de ejecución local](LOCAL.md). La [revisión de contratos](CONTRACT_REVIEW.md) describe las correcciones de integración y sus límites.

La [revisión de código y lógica](CODE_REVIEW.md) recoge las correcciones posteriores, pruebas y pendientes confirmados.

El [seguimiento de mapa, rutas y permisos](docs/03%20Implementaci%C3%B3n/Sprint%203/06%20Continuidad%20mapa%20rutas%20y%20permisos%20V_1_0_0.md) documenta la continuidad del Sprint 3 y los límites de integración pendientes.

## Cierre académico del Sprint 4 — Inspección 5 (2026-11-16)

La entrega final del **Sprint 4** se consolida en la carpeta [docs/03 Implementación/Sprint 4/](docs/03%20Implementaci%C3%B3n/Sprint%204/). Comprende el 100 % del alcance del backlog (**89/89 Story Points**), suite E2E automatizada con Playwright en Chromium, Firefox y WebKit, evaluación cuantitativa de usabilidad SUS ($n=6$, score 81.67 "Excelente"), tres flujos de CI/CD operativos y despliegue en producción Dokploy.

| Informe Obligatorio (Sprint 4) | Archivo Entregable | Alcance Técnico Verificable |
| :--- | :--- | :--- |
| **01 Revisión del Sprint** | [01 Revisión del Sprint V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%204/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_0_0.md) | Historias completadas (89/89 SP), DoD global, demo a stakeholders de UGEL Huancayo y pendientes post-MVP. |
| **02 Retrospectiva del Sprint** | [02 Retrospectiva del Sprint V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%204/02%20Retrospectiva%20del%20Sprint%20V_1_0_0.md) | Aprendizajes, aciertos, oportunidades de mejora en 4 ejes y 4 acciones SMART (A-17 a A-20). |
| **03 Análisis Playwright** | [03 Analisis PlayWrigth V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%204/03%20Analisis%20PlayWrigth%20V_1_0_0.md) | Suite E2E multi-browser (Chromium/Firefox/WebKit), métricas Web Vitals (TTFB, FCP, LCP), resiliencia y reportes HTML. |
| **04 Usabilidad Cuantitativa** | [04 Usabilidad V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%204/04%20Usabilidad%20V_1_0_0.md) | Evaluación SUS sobre muestra representativa ($n=6$), cálculo paso a paso, puntaje 81.67 (Grado A) y mejoras UI/UX. |

---

## Cierre académico del Sprint 3 — corte QA 2026-10-27

La entrega se consolida en `docs/03 Implementación/Sprint 3/` por decisión explícita del equipo,
que difiere del nombre `Sprint 03` indicado en la consigna. Esta carpeta reúne informes y
antecedentes técnicos; los informes siguientes
prevalecen para distinguir implementación, evidencia y aceptación pendiente. La revisión es
documental: no acredita una nueva demostración ni cumplimiento integral de OWASP/WCAG.

| Informe obligatorio | Alcance verificable |
| --- | --- |
| [01 Revisión del Sprint](docs/03%20Implementaci%C3%B3n/Sprint%203/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_0_0.md) | Historias, DoD, contradicciones, pendientes y matriz de los ocho criterios. |
| [02 Retrospectiva del Sprint](docs/03%20Implementaci%C3%B3n/Sprint%203/02%20Retrospectiva%20del%20Sprint%20V_1_0_0.md) | Aprendizajes y acciones propuestas en cuatro ejes, pendientes de ratificación. |
| [03 Calidad de código](docs/03%20Implementaci%C3%B3n/Sprint%203/03%20Calidad%20de%20c%C3%B3digo%20V_1_0_0.md) | Sonar histórico, servidor UP/API 401, JaCoCo y deuda sin métricas inventadas. |
| [04 OWASP](docs/03%20Implementaci%C3%B3n/Sprint%203/04%20OWASP%20V_1_0_0.md) | Diez categorías oficiales 2025 y hotspots todavía no consultables. |
| [05 WCAG](docs/03%20Implementaci%C3%B3n/Sprint%203/05%20WCAG%20V_1_0_0.md) | Objetivo 2.2 AA, fuentes/contrastes y auditoría de navegador pendiente. |

[Consigna y rúbrica recibidas](docs/03%20Implementaci%C3%B3n/Sprint%203/evidencias/00%20Consigna%20y%20r%C3%BAbrica%20recibidas.md) ·
[Registro de evidencias](docs/03%20Implementaci%C3%B3n/Sprint%203/evidencias/01%20Registro%20de%20evidencias%20QA.md) ·
[Índice documental](docs/DOCUMENTATION_INDEX.md).

El primer Sonar reportado por el usuario dio Gate PASSED, cobertura 85,8 % y duplicación 1,7 %,
con dos problemas abiertos. Los reportes locales posteriores contienen 131 casos acumulados,
129 aprobados y dos omitidos, con JaCoCo de líneas 92,41 % y ramas 69,73 %. Son cortes distintos;
no se afirma que los problemas hayan sido cerrados en Sonar. Las cifras históricas de SP más
abajo no constituyen una nueva aceptación: EN-007/008 y su posible doble conteo requieren conciliación.

## Presentación

**PathSeek** es una plataforma web de optimización de rutas de distribución de última milla para **UGEL Huancayo**, institución educativa con operaciones logísticas. El sistema resuelve el Problema de Ruteo de Vehículos con Ventanas de Tiempo (VRPTW) y consideraciones ambientales (Green VRP) mediante metaheurísticas (Algoritmos Genéticos, Búsqueda Tabú, Colonia de Hormigas o Enfriamiento Simulado).

### Datos clave del proyecto

| Campo                      | Detalle                                             |
| -------------------------- | --------------------------------------------------- |
| **Nombre del proyecto**    | PathSeek                                            |
| **Organización / Cliente** | UGEL Huancayo                                       |
| **Ubicación**              | Atalaya 1280, Huancayo 12006, Perú                  |
| **Tipo de solución**       | Plataforma web de optimización de rutas sostenibles |
| **Área**                   | Logística y distribución de última milla            |
| **Equipo**                 | Equipo PIPRE (Desarrollo)                           |
| **Supervisor / Docente**   | Ing. Daniel Gamarra                                 |
| **Duración**               | 14 semanas (4 iteraciones)                          |
| **Enfoque**                | Híbrido con dominancia ágil (iterativo-incremental) |
| **Presupuesto**            | S/ 500,000 (MVP) + S/ 120,000 anual operativo       |
| **Versión documento**      | V_1_6_0 (cierre Sprint 4 — 2026-11-16)              |

## Índice de documentación

La documentación completa reside en `docs/01 Inicio/` (Fase 01), `docs/02 Planificación/` (Fase 02) y las carpetas `docs/03 Implementación/Sprint 1/`, `docs/03 Implementación/Sprint 2/`, `docs/03 Implementación/Sprint 3/` y `docs/03 Implementación/Sprint 4/` (Fase 03, Implementación por sprint). Cada documento es accesible desde su vínculo relativo.

| Doc | Archivo                                                                                                                                   | Descripción                                                    |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 01  | [01. Selección del enfoque del proyecto V_1_0_0.md](docs/01%20Inicio/01.%20Selecci%C3%B3n%20del%20enfoque%20del%20proyecto%20V_1_0_0.md)  | Enfoque híbrido con dominancia ágil                            |
| 02  | [02. Acta de constitución V_1_0_0.md](docs/01%20Inicio/02.%20Acta%20de%20constituci%C3%B3n%20V_1_0_0.md)                                  | Propósito, objetivos, hitos, presupuesto, riesgos              |
| 03  | [03. Declaración de la visión V_1_0_0.md](docs/01%20Inicio/03.%20Declaraci%C3%B3n%20de%20la%20visi%C3%B3n%20V_1_0_0.md)                   | Visión, KPIs, capacidades del producto                         |
| 04  | [04. Registro de supuestos y restricciones V_1_0_0.md](docs/01%20Inicio/04.%20Registro%20de%20supuestos%20y%20restricciones%20V_1_0_0.md) | Supuestos y restricciones del proyecto                         |
| 05  | [05. Registro de interesados V_1_0_0.md](docs/01%20Inicio/05.%20Registro%20de%20interesados%20V_1_0_0.md)                                 | Interesados, RBAC y comunicación                               |
| 06  | [06. Requisitos funcionales V_1_0_0.md](docs/01%20Inicio/06.%20Requisitos%20funcionales%20V_1_0_0.md)                                     | Catálogo RF-001 a RF-010                                       |
| 07  | [07. Requisitos no funcionales V_1_0_0.md](docs/01%20Inicio/07.%20Requisitos%20no%20funcionales%20V_1_0_0.md)                             | Escenarios de calidad RNF-001 a RNF-009                        |
| 08  | [08. Usuarios V_1_0_0.md](docs/01%20Inicio/08.%20Usuarios%20V_1_0_0.md)                                                                   | Roles, historias de uso, matriz RBAC                           |
| 09  | [09. Reglas de negocio V_1_0_0.md](docs/01%20Inicio/09.%20Reglas%20de%20negocio%20V_1_0_0.md)                                             | Reglas RN-001 a RN-012 y trazabilidad                          |
| 10  | [10. Stack tecnológico V_1_0_0.md](docs/01%20Inicio/10.%20Stack%20tecnol%C3%B3gico%20V_1_0_0.md)                                          | Evaluación y selección del stack                               |
| 11  | [11. Base de datos V_1_0_0.md](docs/01%20Inicio/11.%20Base%20de%20datos%20V_1_0_0.md)                                                     | Modelo conceptual, lógico, físico (DDL)                        |
| 12  | [12. Modelo C4 V_1_0_0.md](docs/01%20Inicio/12.%20Modelo%20C4%20V_1_0_0.md)                                                               | Arquitectura de software (contexto, contenedores, componentes) |
| 13  | [13. Restricciones V_1_0_0.md](docs/01%20Inicio/13.%20Restricciones%20V_1_0_0.md)                                                         | Análisis multidimensional de restricciones                     |

## Fase 02: Planificación del Proyecto

La documentación de la Fase 02 reside en `docs/02 Planificación/`. Cada documento es accesible desde su vínculo relativo.

| Doc | Archivo                                                                                                               | Descripción                                                                            |
| --- | --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 14  | [01 Transformando a ágil V_1_1_0.md](docs/02%20Planificaci%C3%B3n/01%20Transformando%20a%20%C3%A1gil%20V_1_1_0.md)    | Transformación de RF/RNF a Épicas, Historias de Usuario, Enablers y Definition of Done |
| 15  | [02 Artefactos Jira V_1_1_0.md](docs/02%20Planificaci%C3%B3n/02%20Artefactos%20Jira%20V_1_1_0.md)                     | Configuración de Jira Software: jerarquía, backlog, roadmap, sprint y releases         |
| 16  | [03 Registro de riesgos V_1_0_0.md](docs/02%20Planificaci%C3%B3n/03%20Registro%20de%20riesgos%20V_1_0_0.md)           | Matriz de riesgos con severidad P × I y planes de mitigación/contingencia              |
| 17  | [04 Presupuesto del proyecto V_1_0_0.md](docs/02%20Planificaci%C3%B3n/04%20Presupuesto%20del%20proyecto%20V_1_0_0.md) | CAPEX RRHH, licenciamiento, OPEX Cloud y reserva de contingencia                       |

## Fase 03: Implementación del Proyecto (por sprint)

La documentación de la Fase 03 se organiza en `docs/03 Implementación/Sprint 1/`, `docs/03 Implementación/Sprint 2/`, `docs/03 Implementación/Sprint 3/` y `docs/03 Implementación/Sprint 4/`. Cada documento es accesible desde su vínculo relativo y contiene un enlace de retorno a este README.

### Sprint 1 (2026-09-14 a 2026-09-25 · 18/18 SP)

| Doc | Archivo | Descripción |
| --- | --- | --- |
| 18  | [01 Informe de estado del proyecto V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%201/01%20Informe%20de%20estado%20del%20proyecto%20V_1_0_0.md) | Estado del Sprint 1: núcleo logístico (flota, pedidos, conductores) y EN-003 |
| 19  | [02 Registro de Impedimentos V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%201/02%20Registro%20de%20Impedimentos%20V_1_0_0.md) | Impedimentos del Sprint 1 y su resolución |
| 20  | [03 Revisión del Sprint V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%201/03%20Revisi%C3%B3n%20del%20Sprint%20V_1_0_0.md) | Revisión formal con stakeholders: CRUD logístico, RBAC y OpenAPI |
| 21  | [04 Retrospectiva del Sprint V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%201/04%20Retrospectiva%20del%20Sprint%20V_1_0_0.md) | Retrospectiva del Sprint 1 |
| 22  | [05 Justificación de la estructura del código V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%201/05%20Justificaci%C3%B3n%20de%20la%20estructura%20del%20c%C3%B3digo%20V_1_0_0.md) | Fundamento técnico de la organización `frontend/`, `backend/` y `database/` en la raíz |
| 23  | [01 Guía de ejecución local V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%201/01%20Gu%C3%ADa%20de%20ejecuci%C3%B3n%20local%20V_1_0_0.md) | Guía de ejecución local (PostgreSQL, backend, frontend web/móvil) |
| 24  | [02 Guía para IA V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%201/02%20Gu%C3%ADa%20para%20IA%20V_1_0_0.md) | Guía operativa para IA/desarrolladores: contrato, patrones y prohibiciones |

### Sprint 2 (2026-09-28 a 2026-10-09 · 26/26 SP)

| Doc | Archivo | Descripción |
| --- | --- | --- |
| 25  | [01 Informe de estado del proyecto V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%202/01%20Informe%20de%20estado%20del%20proyecto%20V_1_0_0.md) | Estado del Sprint 2: avance 26/26 SP (100%), métricas de calidad, componentes y pendientes |
| 26  | [02 Registro de Impedimentos V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%202/02%20Registro%20de%20Impedimentos%20V_1_0_0.md) | Obstáculos operativos del Sprint 2 (100% resueltos, sin bloqueos técnicos) y trazabilidad |
| 27  | [03 Revisión del Sprint V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%202/03%20Revisi%C3%B3n%20del%20Sprint%20V_1_0_0.md) | Historias completadas (Dashboard, Rutas, APK móvil, VPS), demostración a UGEL Huancayo y PRs |
| 28  | [04 Retrospectiva del Sprint V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%202/04%20Retrospectiva%20del%20Sprint%20V_1_0_0.md) | Aprendizajes, aciertos, oportunidades de mejora en 4 ejes y plan de acción para el Sprint 3 |
| 29  | [05 Justificación de la estructura del código V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%202/05%20Justificaci%C3%B3n%20de%20la%20estructura%20del%20c%C3%B3digo%20V_1_0_0.md) | Fundamento técnico de la organización `frontend/`, `backend/` y `database/` en la raíz |

### Sprint 3 (continuidad y cierre)

| Doc | Archivo | Descripción |
| --- | --- | --- |
| 30  | [06 Continuidad mapa rutas y permisos V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/06%20Continuidad%20mapa%20rutas%20y%20permisos%20V_1_0_0.md) | Mapa geográfico real (flutter_map/OSM), metaheurística SA y filtros de identidad por rol |
| 31  | [07 Mejoras UIUX frontend V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/07%20Mejoras%20UIUX%20frontend%20V_1_0_0.md) | Primera mejora UI/UX con la skill frontend-uiux |
| 32  | [08 Rediseño integral UIUX Pro Max V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/08%20Redise%C3%B1o%20integral%20UIUX%20Pro%20Max%20V_1_0_0.md) | Rediseño integral UI/UX con la skill ui-ux-pro-max |
| 33  | [09 Reoptimizacion incremental EN002 V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/09%20Reoptimizacion%20incremental%20EN002%20V_1_0_0.md) | Reoptimización incremental (US-006/EN-002): contrato, idempotencia y presupuesto |
| 34  | [10 Trazado vial OSRM V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/10%20Trazado%20vial%20OSRM%20V_1_0_0.md) | Geometría por calles (OSRM), estados de fallback y límites |
| 35  | [11 Configuracion usuarios y roles V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/11%20Configuracion%20usuarios%20y%20roles%20V_1_0_0.md) | Configuración: gestión de usuarios y roles (EN-003) |
| 36  | [12 Vinculacion conductor por DNI V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/12%20Vinculacion%20conductor%20por%20DNI%20V_1_0_0.md) | Vinculación de cuenta CONDUCTOR y perfil por DNI |
| 37  | [13 Informe de estado del proyecto Sprint 3 V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/13%20Informe%20de%20estado%20del%20proyecto%20Sprint%203%20V_1_0_0.md) | Cierre del Sprint 3: 31/31 SP, módulos nuevos y pendientes externos |
| 38  | [14 Revisión del Sprint 3 V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/14%20Revisi%C3%B3n%20del%20Sprint%203%20V_1_0_0.md) | Revisión formal: reoptimización, offline, reportes, compensación y clientes |
| 39  | [15 Retrospectiva del Sprint 3 V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/15%20Retrospectiva%20del%20Sprint%203%20V_1_0_0.md) | Retrospectiva y plan de acción A-13 a A-16 |
| 40  | [16 Registro de Impedimentos Sprint 3 V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/16%20Registro%20de%20Impedimentos%20Sprint%203%20V_1_0_0.md) | Impedimentos del Sprint 3 (sin bloqueantes) y limitaciones de alcance |
| 41  | [17 Manual de usuario V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/17%20Manual%20de%20usuario%20V_1_0_0.md) | Manual de usuario por rol (EN-009) |
| 42  | [18 Manual de administrador V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/18%20Manual%20de%20administrador%20V_1_0_0.md) | Manual de administrador: variables, migraciones, endpoints y CI (EN-009) |
| 43  | [19 Análisis del contexto logístico de Huancayo V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%203/19%20An%C3%A1lisis%20del%20contexto%20log%C3%ADstico%20de%20Huancayo%20V_1_0_0.md) | Contexto operativo de UGEL Huancayo y su modelado en la plataforma (EN-009) |

### Sprint 4 (Cierre e Inspección 5 · 89/89 SP · 100%)

| Doc | Archivo | Descripción |
| --- | --- | --- |
| 44  | [01 Revisión del Sprint V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%204/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_0_0.md) | Cierre total del backlog (89/89 SP), DoD global, demostración final a stakeholders de UGEL Huancayo y pendientes post-MVP |
| 45  | [02 Retrospectiva del Sprint V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%204/02%20Retrospectiva%20del%20Sprint%20V_1_0_0.md) | Retrospectiva metodológica, lecciones aprendidas en 4 ejes y plan de acción SMART A-17 a A-20 |
| 46  | [03 Analisis PlayWrigth V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%204/03%20Analisis%20PlayWrigth%20V_1_0_0.md) | Suite E2E multi-navegador con Playwright (Chromium/Firefox/WebKit), métricas Core Web Vitals, latencia API y reportes HTML |
| 47  | [04 Usabilidad V_1_0_0.md](docs/03%20Implementaci%C3%B3n/Sprint%204/04%20Usabilidad%20V_1_0_0.md) | Evaluación psicométrica cuantitativa SUS ($n=6$ evaluadores), cálculo aritmético, puntaje global 81.67 (Grado A) y optimizaciones UI/UX |

## Fase 04: Cierre del Proyecto

La documentación de la Fase 04 reside en `docs/04 Cierre/`. Cada documento es accesible desde su vínculo relativo y contiene un enlace de retorno a este README.

| Doc | Archivo | Descripción |
| --- | --- | --- |
| 48  | [01 Reporte de Estado V_1_0_0.md](docs/04%20Cierre/01%20Reporte%20de%20Estado%20V_1_0_0.md) | Estado al corte del cierre: alcance (89/89 SP), cronograma, costos y proyección post-MVP |
| 49  | [02 Reporte de Variación V_1_0_0.md](docs/04%20Cierre/02%20Reporte%20de%20Variaci%C3%B3n%20V_1_0_0.md) | Desviaciones de cronograma, costo y calidad con causa raíz y respuesta |
| 50  | [03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md](docs/04%20Cierre/03%20Reporte%20de%20An%C3%A1lisis%20de%20Valor%20Ganado%20-%20EVM%20V_1_0_0.md) | EVM con PV/EV/AC, SV/CV, SPI/CPI y las tres fórmulas EAC |
| 51  | [04 Tableros de Control - Híbridos V_1_0_0.md](docs/04%20Cierre/04%20Tableros%20de%20Control%20-%20H%C3%ADbridos%20V_1_0_0.md) | Semáforo RAG por componente y gráficos de desempeño predictivo/ágil |
| 52  | [05 Radiadores de Información V_1_0_0.md](docs/04%20Cierre/05%20Radiadores%20de%20Informaci%C3%B3n%20V_1_0_0.md) | Burndown, burnup, tablero Scrum, mood chart y retrospectivas |
| 53  | [06 Reporte Final del Proyecto V_1_0_0.md](docs/04%20Cierre/06%20Reporte%20Final%20del%20Proyecto%20V_1_0_0.md) | Desempeño global por hitos, riesgos y evaluación del éxito |
| 54  | [07 Reporte Final de Lecciones Aprendidas V_1_0_0.md](docs/04%20Cierre/07%20Reporte%20Final%20de%20Lecciones%20Aprendidas%20V_1_0_0.md) | Matriz de aprendizajes por categoría de gestión y recomendaciones |

## Resumen de objetivos y KPIs

Diagrama Mermaid con el resumen de los objetivos y KPIs recurrentes en la documentación:

```mermaid
graph TD
    subgraph Eficiencia Operativa
        A[Distancia recorrida >= 15%% de reducción]
        B[Combustible >= 12%% de ahorro]
    end
    subgraph Sostenibilidad
        C[Emisiones CO2 >= 10%% de reducción]
        D[Avance carbono neutral en 3 años]
    end
    subgraph Cumplimiento y Tiempo
        E[Cumplimiento ventanas >= 90%%]
        F[Algoritmo <= 45 s / 150 pedidos]
        G[Re-optimización <= 30 s]
    end
    subgraph Calidad del servicio
        H[Disponibilidad >= 99.5%%]
        I[MVP >= 70%% de RF-01 a RF-07]
    end

    PathSeek[PathSeek / UGEL Huancayo] --> A
    PathSeek --> B
    PathSeek --> C
    PathSeek --> D
    PathSeek --> E
    PathSeek --> F
    PathSeek --> G
    PathSeek --> H
    PathSeek --> I
```

## Puntos comunes en todos los documentos

Los siguientes elementos se repiten de forma consistente en todos los documentos:

### Nombre y código del proyecto

- **Proyecto:** PathSeek
- **Código de documento:** DOC-001 a DOC-013 (secuencial por documento)
- **Versión:** V_1_0_0 (versión inicial)
- **Fecha:** 2026-08-25
- **Responsable:** Equipo del proyecto

### Organización y actores

- **Cliente:** UGEL Huancayo
- **Equipo de desarrollo:** Equipo PIPRE
- **Supervisor académico:** Ing. Daniel Gamarra

### Problema que resuelve

- Congestión vehicular en horas punta.
- Costos de combustible y mantenimiento (35% de costos totales).
- Emisiones de ~3.5 toneladas de CO₂ mensuales (flota de 15 camionetas).
- 22% de incumplimiento de ventanas de tiempo.

### Objetivos y KPIs (recurrentes)

- Reducción de distancia recorrida ≥ 15%.
- Reducción de emisiones CO₂ ≥ 10%.
- Cumplimiento de ventanas ≥ 90%.
- Algoritmo en ≤ 45 s para 150 pedidos / 15 vehículos.
- Re-optimización en ≤ 30 s.
- Disponibilidad ≥ 99.5%.
- MVP con ≥ 70% de RF-01 a RF-07.

### Stack tecnológico

**Backend:** Java 17 + Spring Boot 4.1 · **Frontend:** Flutter (Dart) · **Base de datos:** PostgreSQL · **Mapas:** flutter_map / OpenStreetMap

**Arquitectura:** **Cliente-Servidor** — el frontend SPA Flutter (web para operador/dashboard y modo móvil para conductor, con caché offline) es el cliente, y consume la API REST de Spring Boot (servidor único) mediante HTTPS/JSON. El servidor centraliza la lógica de negocio, la persistencia (PostgreSQL, migraciones Flyway) y albergará el módulo de optimización. El caché distribuido (Redis) es arquitectura objetivo, no parte del MVP.

Ver la [lista de justificaciones](docs/01%20Inicio/10.%20Stack%20tecnol%C3%B3gico%20V_1_0_0.md) completa en el documento 10 y las decisiones en [ADR-07](docs/01%20Inicio/12.%20Modelo%20C4%20V_1_1_0.md).

#### Justificaciones de la elección (Flutter + Spring Boot)

1. **Frontend multi-plataforma (Flutter/Dart):** Flutter usa Dart (tipado estático, hot reload, compilación nativa). Una sola base de código cubre web (operador/dashboard) y móvil (conductor), acelerando el MVP.
2. **Spring Boot como backend maduro:** Framework Java consolidado con seguridad (Spring Security), validación (Bean Validation), persistencia (Spring Data JPA), migraciones (Flyway) y OpenAPI integrados.
3. **Tipado estático en todo el stack:** Frontend en Dart (null safety) y backend en Java (records, validación declarativa); mantenibilidad y calidad en toda la solución.
4. **Flutter como framework empresarial:** UI declarativa por widgets, gestión de estado con Provider/BLoC, navegación con Navigator/go_router, formularios con validación y clientes HTTP (http/dio) para dashboard, mapas y reportes.
5. **Concurrencia y rendimiento (HikariCP + JPA):** Atiende el dashboard en tiempo real y el volumen de 1,000 pedidos / 50 vehículos; el cómputo de la metaheurística (≤ 45 s) se aislará en hilos dedicados.
6. **Optimización en JVM:** Metaheurísticas para VRPTW/Green VRP implementadas en Java dentro del mismo backend (objetivo RF-003).
7. **Costo de infraestructura moderado:** MVP monoinstancia (API + PostgreSQL), alineado al presupuesto y criterios eco-diseño; escalado horizontal como objetivo.
8. **Código abierto:** Spring Boot, Flutter y PostgreSQL cumplen RES-07.
9. **PostgreSQL:** Soporte geográfico (PostGIS) para rutas y coordenadas.
10. **Componentes reutilizables:** Widgets reutilizables de Flutter aceleran RF-004, RF-005 y RF-010.
11. **Arquitectura cliente-servidor:** Frontend Flutter (cliente, web + móvil con offline) ↔ API REST Spring Boot (servidor único) por HTTPS, con separación de responsabilidades y escalamiento independiente del servidor.

### Estándares y normativa (aplicados en todos)

- ISO/IEC 25010 (calidad de software)
- OWASP Top 10 (seguridad)
- WCAG 2.1 AA (accesibilidad)
- ISO 14083 (huella de carbono logística)
- Ley N.° 29733 (Protección de Datos Personales)
- Ley N.° 30224 (Ley de Tránsito)
- Decreto Supremo N.° 033-2012-MTC (restricción vehicular)
- W3C (validación de código)

## Convenciones de archivos

- **Formato:** Markdown (`.md`) nativo con encabezados, tablas, diagramas Mermaid y fragmentos SQL.
- **Nomenclatura:** `NN. Nombre del documento V_1_0_0.md` en `docs/01 Inicio/`; en `docs/02 Planificación/` y en las carpetas `docs/03 Implementación/Sprint 1/`, `docs/03 Implementación/Sprint 2/` y `docs/03 Implementación/Sprint 3/` los artefactos usan `NN Nombre del documento V_1_0_0.md`.
- **Versionamiento:** La versión inicial es `V_1_0_0.md`; cambios menores `V_1_1_0`; revisiones estructurales `V_2_0_0`. Se preserva el historial en Git.
- **Calidad de requisitos:** Prohibidos términos ambiguos ("fácil", "eficiente", "adecuado") y diseño técnico prematuro en descripciones atómicas.

## Despliegue y Actualización en Producción (VPS)

Para actualizar el sistema completo (Frontend Web + APK Móvil, Backend Java y Base de Datos PostgreSQL) en la VPS (`169.58.74.99`), podés ejecutar la actualización directamente vía SSH o paso a paso en el servidor.

### Opción 1: Ejecución remota directa vía SSH (Recomendada)
Desde tu terminal local:
```bash
ssh <usuario>@169.58.74.99 "cd ~/pathseek && git pull origin main && chmod +x scripts/deploy-vps.sh && ./scripts/deploy-vps.sh"
```

### Opción 2: Ejecución manual paso a paso en la VPS (`~/pathseek`)
```bash
# 1. Obtener la última versión del código fuente
git pull origin main

# 2. Asegurar que PostgreSQL esté activo y aplicar migración aditiva de Sprint 3
docker compose -f docker-compose.prod.yml up -d postgres
docker exec -i pathseek-postgres psql -U pathseek_prod -d pathseek_prod < database/05_incremental_reoptimization.sql

# 3. Reconstruir imágenes y reiniciar servicios en segundo plano
docker compose -f docker-compose.prod.yml up -d --build --remove-orphans

# 4. Validar salud de la plataforma
curl -k https://localhost/api/v1/health
curl -k -I https://localhost/
```

### URLs de Producción y Recursos
- **Plataforma Web (Dashboard / Operador):** `https://169.58.74.99/`
- **Descarga Directa de App Móvil (APK Conductor):** `https://169.58.74.99/downloads/pathseek.apk`
- **API Health Check:** `https://169.58.74.99/api/v1/health`
- **Credenciales de Acceso Demo:**
  - **Administrador:** `admin@pathseek.pe` / `Admin123!`
  - **Operador:** `operador@pathseek.pe` / `Admin123!`
  - **Conductor:** `conductor.juan@pathseek.pe` / `Admin123!`

## Fuentes de verdad

La documentación se genera a partir de la consigna del proyecto "PathSeek" – Optimizador de Rutas Sostenibles para UGEL Huancayo, y de los documentos existentes en `docs/01 Inicio/` (01-05). Los archivos referenciales originales (`requirements.md`, `rules2.md`) fueron solo de referencia y ya no forman parte del repositorio.

## Cómo leer

1. Revisa `docs/01 Inicio/` en orden numérico (01 → 13) para una lectura secuencial.
2. Continúa con `docs/02 Planificación/` (01 → 04) y con la Fase 03 en `docs/03 Implementación/Sprint 1/`, `docs/03 Implementación/Sprint 2/`, `docs/03 Implementación/Sprint 3/` y `docs/03 Implementación/Sprint 4/`.
3. Cierra con la Fase 04 en `docs/04 Cierre/` (01 → 07): reportes de estado, variación, EVM, tableros, radiadores, reporte final y lecciones aprendidas.
4. Cada documento incluye su propio "Control de versiones" y "Referencia" al final.

## Control de versiones

| Versión | Fecha | Descripción | Responsable |
| --- | --- | --- | --- |
| V_1_0_0 | 2026-09-07 | Creación inicial del README con el índice de las fases 01 y 02. | Equipo PIPRE |
| V_1_1_0 | 2026-09-29 | Sincronización con el Sprint 1: se agrega la Fase 03 (Implementación) con enlaces a los entregables, se retiran referencias a documentos eliminados y se actualiza el versionamiento. | Equipo PIPRE |
| V_1_2_0 | 2026-10-06 | Sincronización con los entregables del Sprint 2: actualización de la Fase 03 (Implementación), enlaces relativos de ida y vuelta y despliegue en producción. | Equipo PIPRE |
| V_1_3_0 | 2026-10-25 | Cierre del Sprint 3: Fase 03 reorganizada por carpetas `docs/03 Implementación/Sprint 1/`, `docs/03 Implementación/Sprint 2/` y `docs/03 Implementación/Sprint 3/` (recuperación del Sprint 1, reubicación del Sprint 2 y entregables completos del Sprint 3). | Equipo PIPRE |
| V_1_4_0 | 2026-10-25 | Cierre del Sprint 3 corregido a 31/31 SP (75/89, 84.3 %) y 124 pruebas backend; Fase 03 consolidada dentro de `docs/03 Implementación/`. | Equipo PIPRE |
| V_1_5_0 | 2026-10-27 | Corte documental QA: se registran los informes obligatorios del Sprint 3 (revisión, retrospectiva, calidad, OWASP y WCAG) y las cifras del corte QA. | Equipo PIPRE |
| V_1_6_0 | 2026-11-16 | Cierre del Sprint 4 (89/89 SP): se incorpora la Fase 04 (`docs/04 Cierre/`) con los 7 documentos de gestión y cierre exigidos por la consigna de evaluación final. | Equipo PIPRE |

