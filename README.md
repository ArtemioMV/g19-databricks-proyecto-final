# Ingeniería de Datos e IA con Databricks

## Proyecto Final - Productos de Datos Batch y Real Time

**Autor:** Artemio Marín Vilcazan  
**Grupo:** G19  
**Institución:** Smart Data  
**Docente:** Andrés Forero  
**Periodo:** Diciembre 2026

## Descripción del proyecto

Implementación de dos productos de datos, Comercial y Telemetría, 
mediante arquitectura Medallón en Databricks, utilizando 
procesamiento Batch y Structured Streaming.

## Arquitectura

Landing → Bronce → Plata → Oro → Dashboards AI/BI

## Producto Comercial - Batch

- Ingesta incremental mediante COPY INTO.
- Gestión histórica de dimensiones con SCD Tipo 2.
- Evolución de esquema.
- Limpieza, deduplicación y transformación de datos.
- Indicadores comerciales mediante funciones de ventana.
- Orquestación con Job programado.
- Ejecución condicional según disponibilidad de archivos nuevos.

### Resultados

| Indicador | Resultado |
|---|---:|
| Ventas válidas | 70 |
| Unidades vendidas | 207 |
| Monto total de ventas | 3,530,000 |
| Ticket promedio | 50,428.57 |

### Dashboard Comercial

[Ver Dashboard Comercial](https://dbc-40ec7a5d-3a73.cloud.databricks.com/dashboardsv3/01f1fbeb441a12038eb11927efeea385/published?o=7474655645928779)

## Producto Telemetría - Real Time

- Ingesta mediante Spark Structured Streaming.
- Procesamiento incremental con AvailableNow y checkpoints.
- Transformación mediante foreachBatch y MERGE.
- Validación de temperaturas y deduplicación de lecturas.
- Análisis de tendencias y ventanas de tiempo.
- Orquestación mediante trigger File Arrival.

### Resultados

| Indicador | Resultado |
|---|---:|
| Archivos procesados | 10 |
| Registros en Bronce | 200 |
| Lecturas válidas en Plata | 160 |
| Temperaturas descartadas | 20 |
| Dispositivos monitoreados | 4 |
| Lecturas en alerta | 65 |
| Porcentaje de alertas | 40.63% |

### Dashboard Telemetría

[Ver Dashboard Telemetría](https://dbc-40ec7a5d-3a73.cloud.databricks.com/dashboardsv3/01f1fbefc52b1cbda67da1746f9876ca/published?o=7474655645928779)

## Tecnologías utilizadas

- Databricks Free Edition
- Apache Spark
- Python y PySpark
- Spark SQL
- Delta Lake
- Unity Catalog
- Structured Streaming
- Lakeflow Jobs
- AI/BI Dashboards
- Git y GitHub

## Validaciones implementadas

- Calidad e integridad de datos.
- Procesamiento incremental.
- Idempotencia en ambos productos.
- Evolución de esquema.
- Reinicio controlado mediante parámetros.
- Ejecución automatizada de los Jobs.

## Estado del proyecto

Implementación finalizada y validada.

Los dashboards publicados requieren permisos de acceso
al Workspace de Databricks.
