# Auditoría del CV — Mauricio Nahuel García

Fecha: 30/11/2026 · Mercado: Data Engineering / Data Ops junior, Buenos Aires (AMBA) + remoto Argentina

## Lectura del perfil

Analista de datos con alrededor de 2 años en monitoreo y soporte de procesos de datos (NewVertical → Grupo Peñaflor y Pan American Energy). Apunta a pasar a **Data Engineer Jr**. Lo que respalda ese salto es el proyecto **AndesCrédito** (Azure + Databricks + Terraform + CI/CD).

## Puntaje: 6,5 / 10

Tiene logros cuantificados reales (65% menos errores; monitoreo de 2 h a 10–30 min) y un proyecto con un stack que hoy piden las ofertas semi senior. Pero **el CV no tiene fechas**, el **diseño a dos columnas desordena el texto para los ATS** y **no figura el nivel de inglés**. Un reclutador suele descartar por cualquiera de esas tres cosas.

| Dimensión | Puntaje | Por qué |
|---|---|---|
| Primera impresión (10 s) | 6/10 | El título "Data Engineer Jr" está bien, pero sin fechas no se puede saber la seniority |
| Compatibilidad ATS | 5/10 | Dos columnas: al extraer el texto, "Perfil Profesional" queda metido en medio de los bullets de experiencia. Íconos (☎ ✉ ⌂ GH) en lugar de etiquetas |
| Evidencia y cuantificación | 8/10 | Muy buena para un perfil junior |
| Relevancia para el rol objetivo | 7/10 | El stack es exacto, pero la experiencia laboral es de soporte/monitoreo y el puente depende del proyecto |
| Estructura y legibilidad | 6/10 | El bloque de habilidades blandas ocupa espacio sin aportar. El nombre está partido en dos líneas |
| Lenguaje y tono | 8/10 | Verbos en primera persona y orientados a resultados. Bien |

## Lo que ve un reclutador en 10 segundos

1. **No hay fechas en ningún puesto.** Lo primero que se busca es "¿cuánto tiempo y cuándo?". Sin fechas se lee como que algo se esconde. *Es el arreglo de mayor impacto.*
2. **No figura el inglés.** Lovelytics pide intermedio/avanzado y la mayoría de las consultoras de datos también. Si no aparece, se asume que no hay.
3. **"Mantuve pipelines de datos en SSAS".** SSAS (Analysis Services) son cubos/modelos, no pipelines. Un entrevistador técnico lo va a notar. Si era **SSIS**, hay que corregirlo: es un keyword de ETL que piden varias ofertas.
4. El formato a dos columnas es lindo para leer en PDF, pero un ATS mezcla las columnas.
5. LinkedIn aparece solo como "Nahuel García", sin URL.
6. Formación: técnico electromecánico, sin carrera de sistemas. Algunas ofertas piden título. Se compensa con certificación y proyecto (ver abajo).

## Inconsistencias públicas (repo y perfil)

- El README de GitHub (`MauricioGarcia98`) dice **SSIS / SQL Server** y muestra proyectos "en desarrollo". El CV dice **SSAS** y su proyecto estrella (AndesCrédito) está en **otra cuenta** (`M4urici0N4ahuelG4rci4`). Un reclutador que haga clic ve dos perfiles distintos. Hay que unificar y fijar AndesCrédito arriba.

## 20 roles para los que sos buen candidato

**Directos** (los que se publican así en AR)
1. Data Engineer Jr / Ingeniero de Datos Jr: el proyecto calza 1:1
2. Data Engineer Trainee / programas "Data School": piden SQL avanzado + Python, sin experiencia
3. Analista de Data Operations / DataOps Jr: es lo que ya hacés
4. Analista de Monitoreo de Procesos / Batch: es tu puesto actual
5. Analista de Soporte de Datos / Data Support Analyst
6. Production Support Analyst (SQL)
7. Application Support Analyst (SQL)
8. Analista ETL Jr
9. Databricks Data Engineer Jr (consultoras partner de Databricks)
10. Analista de Calidad de Datos / Data Quality Analyst

**Adyacentes**
11. Analista de Datos Jr / Data Analyst Jr (SQL + Python)
12. Analista BI Jr: tenés SSAS, Metric View y dashboard
13. Analytics Engineer Jr: modelado gold y métricas unificadas
14. Analista de Reporting / Reporting Analyst
15. Analista de Sistemas Jr con foco en datos (industria energía / consumo masivo)
16. SRE / Monitoring Analyst con foco en datos

**Stretch** (alcanzables con lo que ya está en el CV)
17. Data Engineer SSr con Azure + Databricks + Terraform: tu proyecto cubre el stack completo
18. Platform / Cloud Data Engineer Jr (IaC + CI/CD + OIDC)
19. Lakehouse / Unity Catalog Engineer Jr (gobierno de datos, PII, linaje)
20. Analista Funcional técnico SQL/Azure

## Keywords ATS

| Grupo | Keyword | Estado |
|---|---|---|
| Hard | SQL, Python, Spark SQL, Databricks, Azure, Terraform, GitHub Actions, Git, Docker, PostgreSQL | presente |
| Hard | PySpark | débil: dice Spark SQL; si escribiste PySpark en el proyecto, hay que nombrarlo |
| Hard | ETL / ELT | **faltante**: no figura textual, aunque es lo que hacés |
| Hard | Delta Lake | débil: implícito en el lakehouse medallón |
| Hard | Azure Data Lake Storage (ADLS Gen2) | presente como "ADLS": agregá la expansión |
| Hard | Kafka / streaming | presente |
| Hard | SSIS / SQL Server | **a confirmar** (README sí, CV no) |
| Hard | Power BI | faltante: solo si lo usaste de verdad |
| Rol | Data pipelines, data quality, monitoring, incident management, root cause analysis, DataOps, CI/CD, Infrastructure as Code (IaC) | presente o débil: escribirlos así, literal |
| Cert | Databricks Certified Data Engineer Associate | **brecha real**: no está en el CV y es la de mayor retorno para tu stack |
| Cert | Microsoft Certified: Azure Data Engineer Associate (DP-203) / Fabric (DP-700) | brecha real |
| Idioma | Inglés (nivel) | **faltante** |

## Camino a 10 (ordenado por impacto/esfuerzo)

**Lo resuelvo yo reescribiendo (fase 2)**
- Pasar a una columna, apta para ATS, con etiquetas de texto en lugar de íconos. +1,5 · inmediato
- Agregar ETL/ELT, PySpark (si aplica), Delta Lake, DataOps, IaC y la expansión de ADLS. +0,5
- Sacar el bloque de habilidades blandas y meter esa evidencia en los bullets. +0,3
- Entregarlo en .docx, .pdf y Markdown, en español y en inglés.

**Necesito datos tuyos** (ver preguntas abajo)
- Fechas de cada puesto. +1
- Nivel de inglés. +0,5
- Confirmar si era SSAS o SSIS. +0,3

**Fuera del CV**
- Certificación **Databricks Data Engineer Associate** (~2–4 semanas de estudio). Es lo que más compensa la falta de título. Techo realista sin ella: 8,5. Con ella: 9+.
- Unificar GitHub y fijar AndesCrédito en el perfil principal.
