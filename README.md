# Liofilización de Alimentos de Producción Local en Tierra del Fuego
### PID PP9884 — UTN Facultad Regional Tierra del Fuego

[![Estado del proyecto](https://img.shields.io/badge/Estado-Ejecución%20finalizada%2003%2F2026%20·%20informe%20de%20cierre%20en%20revisión-blue)](preprint/informe_cierre.pdf)
[![Web](https://img.shields.io/badge/Web-qa3ds.github.io-green)](https://qa3ds.github.io)
[![UTN FRTDF](https://img.shields.io/badge/Institución-UTN%20FRTDF-lightgrey)](https://frtdf.utn.edu.ar)
[![Grupo QA3DS](https://img.shields.io/badge/Grupo-QA3DS-green)](https://qa3ds.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-QA3DS-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/company/qu%C3%ADmica-aplicada-al-ambiente-los-alimentos-y-el-desarrollo-sostenible)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-QA3DS_Lab-00CCBB?logo=researchgate&logoColor=white)](https://www.researchgate.net/lab/Quimica-aplicada-al-Ambiente-los-Alimentos-y-el-Desarrollo-Sostenible-Ariel-Lujan-Giamportone)

---

## Sobre el proyecto

Este repositorio documenta el **Proyecto de Investigación y Desarrollo (PID PP9884)** de la UTN Facultad Regional Tierra del Fuego:

> **"Análisis del Proceso de Liofilizado Aplicado a Alimentos de Producción Local/Regional en la Provincia de Tierra del Fuego"**

El proyecto estudia la aplicación del proceso de **liofilización (freeze-drying)** para la conservación y valorización de productos alimentarios locales de la Patagonia Austral, con foco en el desarrollo de protocolos reproducibles para productores regionales.

**Período:** 01/04/2023 – 31/03/2025, prorrogado hasta el 31/03/2026 (Disposición SCyT N.º 0001/2025). La ejecución financiada terminó; el informe de cierre está en revisión y el análisis de la matriz ruibarbo continúa (ver `docs/gestion/`).
**Código SICyT:** PAPPTF0009884

---

## Grupo de investigación

**QA3DS — Química Aplicada al Ambiente, los Alimentos y el Desarrollo Sostenible**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-QA3DS-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/company/qu%C3%ADmica-aplicada-al-ambiente-los-alimentos-y-el-desarrollo-sostenible) [![ResearchGate](https://img.shields.io/badge/ResearchGate-QA3DS_Lab-00CCBB?logo=researchgate&logoColor=white)](https://www.researchgate.net/lab/Quimica-aplicada-al-Ambiente-los-Alimentos-y-el-Desarrollo-Sostenible-Ariel-Lujan-Giamportone)

### Equipo docente

| Nombre | Rol | Área |
|---|---|---|
| Ing. Pesq. Ariel Luján Giamportone | Director | Química / Ingeniería Pesquera |
| Ing. Industrial Javier Alfarano | Investigador de Apoyo | Ing. Industrial |
| Ing. Quím. María Victoria Cornejo | Investigadora | Ing. Química |
| Ing. Quím. Pamela Rocío Flores | Investigadora | Ing. Química |
| Dra. Milagro Mottola | Investigadora | Química |
| Dr. Tomás Chalde | Investigador de Apoyo | Ciencias |

### Equipo de alumnos (2025)

| Nombre | Carrera | Beca |
|---|---|---|
| Angélica Cárcamo | Ing. Química (graduada) | BINID |
| Emanuel Silva Naveas | Ing. Electromecánica | BINID |
| Ricardo Heredia | Ing. Electromecánica | BINID |
| Matías Álvarez | Ing. Química | BINID |
| Gabriel Costilla | Ing. Pesquera | — |
| Jorge Rojas Flores | Ing. Pesquera | — |
| Facundo Gutiérrez | Ing. Química | — |

---

## Matriz de investigación

El proyecto trabaja con **ruibarbo** (*Rheum rhabarbarum* L.) como matriz principal.

| Matriz | Estado | Experimentos |
|---|---|---|
| 🌿 Ruibarbo | ✅ Activa | 3 experimentos completos + Exp4 en marcha |
| 🌱 Salicornia | ❌ Descartada | — |
| 🦔 Erizo de mar | ❌ Descartada | — |

**Origen de las muestras:** Huerta doméstica de Virginia Saldivia (Río Grande) y Estancia Viamonte (30 km de Río Grande).

### Resultados experimentales clave (Ruibarbo)

**Dataset compilado:** 261 observaciones válidas (3 meses × 3 pretratamientos × 10 tiempos × ~3 réplicas)

| Parámetro | Valor |
|---|---|
| Humedad fresca | 94.3–94.6% BH |
| Tiempo óptimo de liofilización | **48 h** (CONGELADO y ULTRACONGELADO) · 72 h (FRESCO) |
| Pérdida de peso máxima | ~94.2% BH |
| Condiciones del equipo | T cond. -36 a -41°C · P 0.94–2.432 mmHg |

**Modelo de Page (cinética de secado):**

| Pretratamiento | k | n | R² | RMSE |
|---|---|---|---|---|
| FRESCO | 0.0456 | 0.7714 | 0.764 | 0.0920 |
| CONGELADO | 0.1072 | 0.8126 | 0.918 | 0.0538 |
| ULTRACONGELADO | 0.1067 | 0.8323 | 0.924 | 0.0531 |

**ANOVA Tipo II:** R² = 0.923 · Pretratamiento F=25.18*** · Tiempo F=322.97*** · Mes p=0.10 (ns → reproducibilidad confirmada)

**Kruskal-Wallis en meseta:** 36h p=0.51 (ns), 48h p=0.18 (ns) → pretratamientos equivalentes en equilibrio

---

## Equipamiento

- **Liofilizador:** RIFICOR LT-8 (Argentina) — 8 frascos independientes — disponible en UTN FRTDF Río Grande
- **Balanza analítica:** OHAUS AR2140 (210g cap., 0.1mg legibilidad)
- **Balanza portátil:** OHAUS CR (2200g, 1g)
- **Selladora al vacío:** Turbosaver + bolsas/rollos gofrados

---

## Estado de entregables

```
GRUPO A — TÉCNICO-CIENTÍFICOS
  A1 Marco normativo de calidad         ✅ Completado
  A2 Protocolo liofilización — Ruibarbo 🔄 En proceso (~75%)
  A5 Resultados experimentales          🔄 En proceso (~75%)

GRUPO B — TRANSFERENCIA AL MEDIO
  B1 Manual técnico-económico           🔄 En proceso (~65%) [CRÍTICO]
  B2 Informe final del PID              ⏳ Pendiente [OBLIGATORIO]
  B3 Vinculación y transferencia        🔄 En proceso

GRUPO C — FORMACIÓN Y DIFUSIÓN
  C1 Consolidación grupo QA3DS          ✅ Completado
  C2 Artículos de divulgación           🔄 En proceso (2 redactados)
  C3 Presentaciones en jornadas         🔄 En proceso

GRUPO D — EMERGENTES
  D1 Estudio de escalado                ✅ Completado
  D2 Artículo científico indexado       ⏳ Pendiente
  D3 Propuesta nuevo PID 2026           ⏳ Pendiente
  D4 Dashboard integral del proyecto    ✅ Completado
```

Estado de los entregables según el último seguimiento del proyecto; el detalle está en `docs/entregables/` y en el informe de cierre.

---

## Estructura del repositorio

```
/
├── README.md
├── resultados_clave.md                    ← resumen de resultados estadísticos (generado del notebook)
├── analisis_experimentos_compilado.ipynb  ← análisis completo: 261 observaciones, Page, ANOVA, Kruskal-Wallis
├── docs/
│   ├── protocolos/SOP-LIO-RUI-v1.md       ← procedimiento operativo de liofilización de ruibarbo
│   ├── entregables/                       ← A2, A5, B1, B2
│   ├── B1-manual-tecnico-economico.md
│   ├── metodologia-estadistica.md
│   └── gestion/                           ← presupuestos y gestiones de análisis externos
├── dashboard/                             ← ETL (Excel → SQLite) y app Dash de 4 pestañas
├── figuras/                               ← 6 figuras PNG del análisis
├── preprint/
│   ├── main.tex · main.pdf                ← preprint sobre la cinética de liofilización (marzo 2026)
│   ├── informe_cierre.tex · .pdf          ← informe de cierre del PID (borrador en revisión)
│   └── referencias.bib
└── .github/ISSUE_TEMPLATE/                ← plantillas de reporte de avance y de solicitud de insumos
```

Las planillas de datos originales no están en el repositorio; la base SQLite del dashboard se genera con
`dashboard/etl.py` (ver `dashboard/README.md`).

---

## Metodología

1. **Selección de materia prima** — criterios de calidad, origen y preparación
2. **Liofilización** — curvas de humedad vs. tiempo (método gravimétrico indirecto)
3. **Caracterización del producto** — análisis fisicoquímicos (humedad, proteínas, lípidos, carbohidratos, aw), microbiológicos y sensoriales
4. **Análisis estadístico** — Modelo de Page, ANOVA Tipo II, Kruskal-Wallis, correlaciones Spearman, PCA
5. **Transferencia** — manual técnico-económico para productores de TDF

---

## Alianzas estratégicas

| Organización | Rol |
|---|---|
| Estancia Viamonte (Río Grande) | Proveedor de materia prima — convenio en proceso |
| IIByT CONICET-UNC (Córdoba) | Análisis de actividad de agua (DVS) |
| CIATI (Bariloche) | Análisis microbiológico y rotulado nutricional |
| ICTA — FCEFyN UNC (Córdoba) | Evaluación sensorial |
| CADIC-CONICET (Ushuaia) | Capacitación inicial (nov 2022) |

---

## Publicaciones y presentaciones

- **Preprint** — *Cinética de liofilización de ruibarbo patagónico (Rheum rhabarbarum L.): efecto del pretratamiento
  térmico sobre la velocidad de secado y el tiempo óptimo de proceso* (versión preliminar, marzo 2026, sin revisión
  por pares): [`preprint/main.pdf`](preprint/main.pdf)
- **Informe de cierre del PID** (borrador en revisión): [`preprint/informe_cierre.pdf`](preprint/informe_cierre.pdf)
- **La Lupa** — 2 artículos de divulgación redactados (pendientes de envío)
- **Jornadas CyT UTN FRTDF** — Presentación oct 2023
- **Colegio de Ingenieros TDF** — Poster QA3DS
- **Semana del Ambiente** — Municipio Río Grande 2025

---

## Contacto

**Director del proyecto:** Ing. Pesq. Ariel Luján Giamportone
**Institución:** UTN Facultad Regional Tierra del Fuego
**Grupo QA3DS:** [Web](https://qa3ds.github.io) · [GitHub](https://github.com/QA3DS) · [LinkedIn](https://www.linkedin.com/company/qu%C3%ADmica-aplicada-al-ambiente-los-alimentos-y-el-desarrollo-sostenible) · [ResearchGate](https://www.researchgate.net/lab/Quimica-aplicada-al-Ambiente-los-Alimentos-y-el-Desarrollo-Sostenible-Ariel-Lujan-Giamportone)

---

*PID PP9884 — UTN FRTDF · Río Grande, Tierra del Fuego, Argentina*
