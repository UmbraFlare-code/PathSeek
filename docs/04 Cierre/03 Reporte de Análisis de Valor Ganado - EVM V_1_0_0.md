[← Volver al README Principal](../../README.md)

# Reporte de Análisis de Valor Ganado - EVM (Earned Value Analysis Report)

- **Proyecto:** PathSeek — Optimización de Rutas Sostenibles para UGEL Huancayo | **Presupuesto hasta la Conclusión (BAC):** S/ 29,663 | **Estado General:** Proyecto cerrado a tiempo (SPI = 1.00) y por debajo del costo planificado (CPI = 1.13) | **Versión:** 1.0.0
- **Código del documento:** DOC-039

> **Bases de medición:** BAC = S/ 29,663 según DOC-017 (RRHH S/ 24,360 + licencias S/ 0 + cloud S/ 2,125 + reserva S/ 3,178). El valor ganado se calcula como `BAC × (Story Points completados / 89 SP del backlog)`, en coherencia con el burn-up ágil verificado sprint a sprint (18 → 44 → 75 → 89 SP). El costo real proviene de las horas efectivas registradas por rol (× tarifas del presupuesto) más la infraestructura realmente contratada (VPS única con Dokploy). Al cierre, el 100 % del backlog está entregado y verificado, por lo que EV = BAC y las tres fórmulas de EAC convergen al costo real.

---

## 1. Métricas de Desempeño EVM

| Métrica / Indicador | Periodo Actual | Acumulado Periodo Actual | Acumulado Periodo Anterior |
| --- | :---: | :---: | :---: |
| **Valor Planificado (PV)** | 4,657 | 29,663 | 25,006 |
| **Valor Ganado (EV)** | 4,657 | 29,663 | 25,006 |
| **Costo Real (AC)** | 4,305 | 26,361 | 22,056 |
| **Variación del Cronograma (SV = EV − PV)** | 0 | 0 | 0 |
| **Variación del Costo (CV = EV − AC)** | +352 | +3,302 | +2,950 |
| **Índice de Desempeño del Cronograma (SPI = EV / PV)** | 1.00 | 1.00 | 1.00 |
| **Índice de Desempeño del Costo (CPI = EV / AC)** | 1.08 | 1.13 | 1.13 |

> Montos en S/. El periodo actual es el Sprint 4 — cierre e Inspección 5 (2026-10-24 a 2026-11-16); el periodo anterior corresponde al cierre del Sprint 3 (corte 2026-10-27).

## 2. Porcentajes de Avance Acumulado (Respecto al BAC)

- **Porcentaje Planificado (PV / BAC):** 100.0 %
- **Porcentaje Ganado (EV / BAC):** 100.0 %
- **Porcentaje Gastado (AC / BAC):** 88.9 %

## 3. Análisis de Desviaciones

- **Causa raíz de la variación del cronograma:** SV = 0: los cuatro sprints entregaron exactamente lo planificado (SPI = 1.00 en todos los cortes). Frente a la línea temporal del acta, el equipo quedó 12 días adelantado (H-05/H-06 cerrados el 2026-11-16 frente al 2026-11-28 planificado), gracias a la velocidad consolidada (18 → 26 → 31 → 14 SP) y a la priorización del núcleo MVP.
- **Impacto en el cronograma:** ninguno; el proyecto cierra sin desviación de cronograma y sin trabajo de desarrollo pendiente. Las acciones A-17 a A-20 son de estabilización y transferencia (etapa de mantenimiento).
- **Causa raíz de la variación del costo:** CV = +S/ 3,302 (favorable): sustitución del plan OPEX (AWS RDS + Redis + monitoreo: S/ 2,125) por una VPS única gestionada con Dokploy (≈ S/ 271 en el proyecto) y licenciamiento íntegro gratuito (S/ 0). Las horas reales excedieron la estimación en 5.9 % (curva de aprendizaje, ajustes OSRM/UIUX, corrección de defectos y auditorías de cierre), sin compensar la economía de infraestructura.
- **Impacto en el presupuesto:** positivo: el costo real cerró 11.1 % por debajo del BAC y la reserva de contingencia de S/ 3,178 no se utilizó.

## 4. Estimaciones a la Conclusión (EAC)

- **Fórmula 1 (EAC = BAC / CPI):** 29,663 / 1.13 = **S/ 26,361**
- **Fórmula 2 (EAC = BAC / (CPI × SPI)):** 29,663 / (1.13 × 1.00) = **S/ 26,361**
- **Fórmula 3 (EAC = AC + [(BAC − EV) / (CPI × SPI)]):** 26,361 + [(29,663 − 29,663) / 1.13] = **S/ 26,361**
- **EAC Seleccionado, Justificación y Explicación:** las tres fórmulas convergen en **S/ 26,361** porque el proyecto está cerrado: EV = BAC (100 % del valor ganado), SPI = 1.00 y el costo real es conocido. El EAC seleccionado equivale al costo real de cierre (**S/ 26,361**), 11.1 % por debajo del BAC, dentro del techo aprobado por el acta (S/ 500,000) y con la reserva de contingencia íntegra. La convergencia de las tres fórmulas valida la consistencia del modelo: no hubo desviaciones de cronograma y el desempeño de costo favorable se mantuvo estable en los dos últimos periodos (1.13 → 1.13).

---

## Control de versiones

| Versión | Fecha | Descripción | Responsable |
| --- | --- | --- | --- |
| V_1_0_0 | 2026-11-16 | Creación inicial: análisis EVM acumulado y del periodo con tres proyecciones EAC al cierre del proyecto (Fase 04: Cierre). | Equipo PIPRE |

## Referencia

- **Presupuesto (BAC):** `docs/02 Planificación/04 Presupuesto del proyecto V_1_0_0.md`.
- **Story Points verificados:** `docs/02 Planificación/02 Artefactos Jira V_1_1_0.md` y `docs/03 Implementación/Sprint 4/01 Revisión del Sprint V_1_0_0.md`.
- **Variaciones narrativas:** `02 Reporte de Variación V_1_0_0.md`.
