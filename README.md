# Invacom Data Warehouse

Solución de inteligencia de negocios y ciencia de datos: Data Warehouse, tablero en Power BI y modelo predictivo con machine learning.

**Universidad Técnica Nacional | Minería de Datos | 2026**

## Proyectos

| Proyecto | Descripción | Documentación |
|---|---|---|
| Proyecto 1 | ETL y modelo dimensional | [Ver PDF](Documentacion%20Proyecto.pdf) |
| Proyecto 2 | KPI gerenciales y Power BI | [Ver PDF](Documentacion%20Proyecto2.pdf) |
| Proyecto 3 | Modelo predictivo de delitos violentos con machine learning | [Ver PDF](Documentacion%20Proyecto3.pdf) |

## Tecnologías

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?logo=apachespark&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811)
![DAX](https://img.shields.io/badge/DAX-555555)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

## Arquitectura

```mermaid
flowchart LR
    A[PostgreSQL] --> B[ETL - PySpark]
    B --> C[SQL Server - DW]
    C --> D[Power BI]
```

## Indicadores gerenciales

| Área | KPI |
|---|---|
| Ventas | Crecimiento interanual y variación mensual |
| Clientes | Ticket promedio y recurrencia |
| Logística | Cumplimiento y tiempo de despacho |
| Rentabilidad | Descuentos y flete sobre ventas |

## Modelo predictivo (Proyecto 3)

Clasifica las denuncias del OIJ 2025 (39 388 registros) como delito **violento** o **contra la propiedad**.

| Paso | Notebook | Contenido |
|---|---|---|
| 1 | `01_analisis_estructural` | Calidad de datos y variable objetivo |
| 2 | `02_preparacion` | Atípicos, multicolinealidad, partición y codificación |
| 3 | `03_modelos` | Regresión Logística y Random Forest |
| 3b | `03b_ajuste_hiperparametros` | GridSearchCV con validación cruzada |
| 4 | `04_impacto_negocio` | Impacto, umbral de decisión y recomendaciones |

**Modelo seleccionado:** Random Forest ajustado · ROC AUC 0,888 · Exactitud 81,1 % · Recall 85,1 %.

## Equipo de trabajo

- Maikel Josue Chaves Salas
- Xavier Gerardo Fernández Zuñiga
- Nayely De Los Ángeles Vega Murillo
- Álvaro Víctor Zamora

**Profesor:** Freddy Gerardo Rocha Boza.

## Gestión del proyecto

[Jira](https://xaviferzun-1784755725349.atlassian.net/) · [GitHub](https://github.com/Maikelch12/invacom-datawarehouse)

---

Universidad Técnica Nacional — Sede Regional de San Carlos.
