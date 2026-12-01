[← Volver al README Principal](../../README.md)

# Tableros de Control Híbridos (Hybrid Dashboards)

- **Proyecto:** PathSeek — Optimización de Rutas Sostenibles para UGEL Huancayo | **Frecuencia de Actualización:** semanal durante ejecución; corte consolidado al cierre (2026-11-16) | **Versión:** 1.0.0
- **Código del documento:** DOC-040

---

## 1. Justificación de Métricas (Principio Less is More)

- **Necesidades de los interesados:** el patrocinador (UGEL Huancayo) necesita saber si el MVP cumplió los criterios de éxito y quedó operativo; el supervisor académico requiere evidencia del control híbrido (EVM predictivo + radiadores ágiles); el equipo necesita señales accionables por sprint (velocidad, defectos, bloqueos) y, en el cierre, el estado de las acciones post-MVP.
- **Criterios de selección de KPIs:** se seleccionaron únicamente **7 indicadores** que cumplen: (1) medibles con datos reales del repositorio, (2) actualizables sin retrabajo, (3) accionables (cada semáforo ámbar tiene una acción asociada A-17 a A-20). Se descartaron métricas de vanidad (commits por día, líneas de código) que no explican desempeño ni riesgo.

## 2. Tabla Semáforo (RAG Chart) por Componente

| Componente / Entregable | Enfoque (Predictivo/Adaptativo) | Estado (🟢 Verde / 🟡 Ámbar / 🔴 Rojo) | Observación / Umbral |
| --- | --- | :---: | --- |
| Backend (Spring Boot 3 + PostGIS) | Predictivo (arquitectura C4/ADR) | 🟢 Verde | 121 pruebas aprobadas, OpenAPI 3.0 sincronizado, p95 < 1200 ms |
| Frontend (Flutter web + APK) | Adaptativo (iterativo por sprint) | 🟢 Verde | 292 pruebas aprobadas, analyze 0, SUS 81.67 (Excelente) |
| Motor de optimización (VRPTW + Green VRP) | Híbrido (heurística + SLAs) | 🟢 Verde | Generación en vivo < 28 s; −16.4 % distancia y −11.2 % CO₂ en demo |
| Base de datos y migraciones | Predictivo (Flyway) | 🟢 Verde | Esquema versionado e idempotente; PostgreSQL 16 + PostGIS estable en producción |
| CI/CD (ci / tests / deploy-production) | Predictivo (GitHub Actions) | 🟢 Verde | Análisis, suites y E2E en verde; despliegue automatizado en Dokploy |
| Calidad E2E y accesibilidad | Híbrido (QA + Playwright) | 🟢 Verde | E2E 100 % en Chromium/Firefox/WebKit; WCAG 2.2 AA verificado (EN-006) |
| Evolución post-MVP (tráfico en vivo, iOS, teselas satelitales) | Adaptativo (backlog evolutivo) | 🟡 Ámbar | Clasificado como deuda evolutiva v2.0; no afecta el cierre del MVP |

## 3. Gráficos de Desempeño Predictivo y Ágil

- **3.1 Tendencias de Variación y Valor Ganado (Líneas):**

```mermaid
xychart-beta
    title "EVM acumulado por corte (S/)"
    x-axis ["Inicio", "S1 (09-25)", "S2 (10-09)", "S3 (10-23)", "S4 (11-16)"]
    y-axis "Soles" 0 --> 30000
    line "PV planificado" [0, 5999, 14664, 25006, 29663]
    line "EV ganado" [0, 5999, 14664, 25006, 29663]
    line "AC real" [0, 5419, 12907, 22056, 26361]
```

— **Interpretación:** PV y EV coinciden en los cuatro cortes: el plan se ganó al 100 % en cada sprint (SPI = 1.00). AC crece por debajo de EV durante todo el proyecto; al cierre la brecha es de S/ 3,302 (CPI 1.13): el proyecto terminó a tiempo y con ahorro de costo.

- **3.2 Flujo Acumulado / Áreas Apiladas:**

```mermaid
xychart-beta
    title "Story Points acumulados (burn-up del backlog)"
    x-axis ["Inicio", "Sprint 1", "Sprint 2", "Sprint 3", "Sprint 4"]
    y-axis "Story Points" 0 --> 100
    line "Completados" [0, 18, 44, 75, 89]
    line "Backlog total" [89, 89, 89, 89, 89]
```

— **Interpretación:** la entrega creció cada sprint (18 → 26 → 31 → 14 SP) y cerró en 89/89 (100 %). El ritmo final confirma la velocidad consolidada y la ausencia de trabajo remanente al cierre.

- **3.3 Relación Costo-Cronograma (SPI vs. CPI con tamaño CSI):**

| Corte | SPI | CPI | CSI (SPI × CPI) | Lectura |
| --- | :---: | :---: | :---: | --- |
| Cierre S1 | 1.00 | 1.11 | 1.11 | A tiempo y bajo costo |
| Cierre S2 | 1.00 | 1.14 | 1.14 | A tiempo y bajo costo |
| Cierre S3 | 1.00 | 1.13 | 1.13 | A tiempo y bajo costo |
| Cierre S4 | 1.00 | 1.13 | 1.13 | A tiempo y bajo costo |

— **Interpretación:** las cuatro burbujas se alinean sobre SPI = 1.00 con CPI ≥ 1.11: el proyecto vivió todo su ciclo en el cuadrante favorable "a tiempo y con ahorro", sin compensaciones entre costo y cronograma (CSI > 1 constante).

- **3.4 Medidores de Estado (Gauges) / Gráficos de Barras:**

```mermaid
pie showData title "Avance del backlog al cierre (89 SP)"
    "Completados y verificados (89 SP)" : 89
```

```mermaid
xychart-beta
    title "Presupuesto: planificado vs. real al cierre (S/)"
    x-axis ["Planificado (PV)", "Ganado (EV)", "Real (AC)"]
    y-axis "Soles" 0 --> 30000
    bar [29663, 29663, 26361]
```

— **Interpretación:** el medidor marca el 100 % del backlog verificado; las barras muestran el 11.1 % de ahorro del costo real frente al planificado, con la reserva (S/ 3,178) intacta y EAC = costo real de S/ 26,361.

---

## Control de versiones

| Versión | Fecha | Descripción | Responsable |
| --- | --- | --- | --- |
| V_1_0_0 | 2026-11-16 | Creación inicial: tablero híbrido consolidado RAG + EVM + radiadores cuantitativos al cierre (Fase 04: Cierre). | Equipo PIPRE |

## Referencia

- **Datos EVM:** `03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md`.
- **Story Points y cierre:** `docs/03 Implementación/Sprint 4/01 Revisión del Sprint V_1_0_0.md`.
- **Radiadores ágiles:** `05 Radiadores de Información V_1_0_0.md`.
