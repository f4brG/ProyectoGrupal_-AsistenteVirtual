# Pipeline de Ingesta de Datos - Actividad 1

## Definición de Pipeline de Datos
Un pipeline de datos es una serie de pasos que transportan datos desde un sistema de origen a un sistema de destino. El propósito es automatizar el movimiento y la transformación de la información para que sea consumible por modelos de Inteligencia Artificial.

## Tipos de Ingesta de Datos

### 1. Ingesta por lotes (Batch Ingestion)
Procesa datos en bloques en intervalos definidos.  
**Herramientas:** Apache Spark, Apache Hadoop, AWS Glue  

### 2. Ingesta en tiempo real (Real-Time Ingestion)
Captura y procesa datos casi instantáneamente.  
**Herramientas:** Apache Kafka, Amazon Kinesis, Google Pub/Sub  

### 3. Ingesta incremental (Incremental Ingestion)
Solo carga datos nuevos o modificados.  
**Herramientas:** Apache NiFi, Airbyte, Fivetran  

### 4. Ingesta por streaming
Flujo continuo de datos procesados en tiempo real.  
**Herramientas:** Apache Kafka, Apache Flink, Spark Streaming  

### 5. Ingesta manual
Carga de datos realizada por usuarios (ej. archivos).  
**Herramientas:** Microsoft Excel, Google Sheets  

### 6. Ingesta programada (Scheduled Ingestion)
Ejecución automática en horarios definidos.  
**Herramientas:** Apache Airflow, Cron, Prefect  

## Descripción del Proyecto
Este script automatiza la extracción de un dataset estructurado, garantizando la trazabilidad mediante logs.

### Características del Script:
- **Automatización:** Ejecución completa mediante bloques funcionales.
- **Trazabilidad:** Generación de un UUID único por ejecución y registro de métricas (cantidad de filas).
- **Estructura:** Organización automática en carpetas `/Data` y `/Logs`.

## Cómo ejecutar
1. Colocar el dataset en la ruta raíz.
2. Ejecutar `python Ingesta.py`.
3. Revisar el archivo generado en `Data/` y el historial en `Logs/Trazabilidad_Ingesta.log`.