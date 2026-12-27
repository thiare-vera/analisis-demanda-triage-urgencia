# 🚑 Análisis de Demanda, Tiempos de Espera y Categorización (Triage ESI) en Urgencia

Proyecto integral de análisis de datos clínicos desarrollado mediante un flujo completo de **Excel / Google Sheets, SQL y Power BI**, orientado al monitoreo de tiempos de atención y cumplimiento de metas por gravedad (Triage ESI).

## 🎯 Objetivo del Proyecto
Evaluar el comportamiento de la demanda en un servicio de urgencia (`n = 500` atenciones simuladas), identificando cuellos de botella por turno, motivos de consulta más frecuentes y tasas de cumplimiento de tiempos de espera según categorización clínica (**ESI 1 a ESI 5**).

## 🛠️ Stack Tecnológico y Flujo de Trabajo
* **Google Sheets / Excel:** Creación de regla lógica de negocio (`CUMPLE_META_ESI`) mediante funciones condicionales anidadas (`SI` + `O`) para auditar tiempos críticos (`≤ 15 min` en ESI 1-2 y `≤ 60 min` en ESI 3).
* **SQL (SQLite):** Consultas analíticas de agregación (`GROUP BY`, `COUNT`, `AVG`, `ROUND`) y filtrado condicional (`WHERE`, `IN`) para extraer indicadores por nivel de gravedad.
* **Power BI Desktop:** Modelado de datos, tarjetas KPI, segmentación dinámica por turno (`Día` / `Noche`) y visualización ejecutiva.

## 📊 Hallazgos Clave
* **Volumen y Espera Global:** `500` atenciones analizadas con un tiempo de espera promedio general de **61,27 minutos**.
* **Priorización Clínica Efectiva:** Los pacientes de riesgo vital inmediato (**ESI 1**) registraron un promedio de espera de **1,3 minutos**, mientras que **ESI 2** promedió **11,8 minutos**.
* **Cumplimiento de Metas:** El **45,2%** de las atenciones cumplió estrictamente dentro del umbral esperado, frente a un **9,2%** fuera de meta y un **45,6%** correspondiente a consultas no críticas (`ESI 4` y `ESI 5`).

## 💻 Consulta Analítica en SQL
![Consulta SQL Triage ESI](Captura%20de%20pantalla%202026-12-07%20220917.png)

## 📈 Dashboard Interactivo (Power BI)
![Dashboard Urgencia Power BI](dashboard_urgencia_esi.pbix.png)
