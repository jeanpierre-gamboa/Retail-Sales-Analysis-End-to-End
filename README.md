<h1 align="center">📊 Análisis de Ventas Retail</h1>
<p align="center"><strong>Pipeline End-to-End: Python + Power BI</strong></p>

![Vista Previa del Dashboard](img/dashboard_final.png)

---

## 📌 Descripción del Proyecto
Este proyecto consiste en un flujo de trabajo completo de análisis de datos, desde la limpieza y preprocesamiento de un dataset de ventas retail utilizando **Python**, hasta la creación de un dashboard interactivo en **Power BI** para la toma de decisiones estratégicas.

El objetivo principal es identificar tendencias de ventas, comportamiento de categorías y métricas de crecimiento mensual (**Month-over-Month**).

## 🛠️ Estructura del Proyecto

### 1. Extracción y Limpieza (ETL)
Se utilizó un entorno de Python para transformar los datos crudos:
* **Normalización** de tipos de datos (fechas y montos).
* **Limpieza**: Manejo de valores nulos y duplicados.
* **Exportación**: Generación de un archivo `.csv` optimizado.

### 2. Modelado de Datos
En Power BI, se aplicaron mejores prácticas de modelado:
* **Tabla de Calendario**: Creación de una tabla `DIM_Calendario` mediante DAX (`CALENDARAUTO`) para garantizar la continuidad temporal.
* **Relaciones**: Establecimiento de esquemas relacionales entre ventas y calendario.

### 3. Métricas y KPIs (DAX)
Se desarrollaron medidas personalizadas para el análisis de negocio:
* **Ventas Totales**: Sumatoria de ingresos brutos.
* **Ticket Promedio (AOV)**: Cálculo dinámico del gasto por transacción.
* **Crecimiento MoM%**: Comparativa de rendimiento respecto al mes anterior utilizando `DATEADD`.

## 📊 Visualizaciones Clave
* **KPI Scorecard**: Seguimiento de ingresos y variaciones porcentuales.
* **Análisis por Categoría**: Treemap interactivo (Electrónica, Ropa, Belleza).
* **Tendencia Temporal**: Gráfico de líneas para visualizar estacionalidad.

## 📋 Cómo Ejecutar el Proyecto
1. Clona este repositorio.
2. Ejecuta el script de Python en la carpeta `/scripts`.
3. Abre el archivo `.pbix` en Power BI Desktop.
4. Actualiza la ruta del origen de datos hacia el CSV generado.

---
## 👤 Autor
**Jeanpierre** - Estudiante de Ingeniería de Sistemas en la [UNJFSC](https://www.unjfsc.edu.pe/)