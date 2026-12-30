# 📊 RappiPlus | Análisis de Datos y Business Intelligence

## 📌 Descripción del proyecto

Este proyecto desarrolla un análisis integral del desempeño de RappiPlus, un servicio de suscripción dentro del ecosistema de Rappi, con el objetivo de transformar datos en información estratégica para la toma de decisiones.

A través de herramientas como Python, SQL y Power BI, se analizaron datos de ventas, costos, marketing y comportamiento de usuarios para evaluar la rentabilidad del negocio, identificar oportunidades de mejora y comprender los factores que influyen en la conversión y retención de clientes.

El proyecto integra procesos de preparación y limpieza de datos, análisis exploratorio, construcción de indicadores clave de rendimiento (KPIs), embudos de conversión, análisis de cohortes y pruebas estadísticas A/B.

Finalmente, se desarrolló un dashboard interactivo en Power BI para facilitar la visualización de resultados y apoyar la toma de decisiones basada en datos.

## 🎯 Objetivo del análisis

Evaluar el desempeño de RappiPlus mediante el análisis de indicadores financieros, comportamiento de usuarios y resultados experimentales, identificando oportunidades de optimización que contribuyan a mejorar la rentabilidad, la conversión y la retención de clientes.

## 🛠️ Herramientas y tecnologías utilizadas

| Herramienta | Aplicación en el proyecto |
|---|---|
| **Python** | Preparación, limpieza, exploración y análisis de datos. |
| **Pandas y NumPy** | Manipulación de datasets, tratamiento de valores faltantes, duplicados y validación de datos. |
| **SQL (PostgreSQL)** | Consultas para analizar el embudo de conversión y la retención de usuarios mediante cohortes. |
| **SciPy y Statsmodels** | Aplicación de pruebas estadísticas para evaluar los resultados del experimento A/B. |
| **Power BI** | Desarrollo de dashboards interactivos para visualizar indicadores de negocio. |
| **DAX** | Creación de medidas para calcular ingresos, costos, ganancias y otros KPIs. |
| **Jupyter Notebook** | Desarrollo y documentación del análisis de datos. |

## 🔍 Metodología del proyecto

El análisis se desarrolló en seis etapas, cada una orientada a responder una pregunta específica del negocio.

### 1. Preparación y calidad de datos
- Exploración y limpieza de datasets de pedidos, catálogo y marketing.
- Identificación y tratamiento de valores faltantes, duplicados e inconsistencias.
- Validación de variables numéricas y análisis de valores extremos.
- Estandarización de datos para garantizar su calidad y consistencia.

### 2. Análisis de rentabilidad
- Cálculo de indicadores financieros: Revenue, Cost y Profit.
- Evaluación del ticket promedio y volumen de productos vendidos.
- Análisis del desempeño por producto y categoría.
- Identificación de limitaciones en la información de costos.

### 3. Análisis del embudo de conversión (Funnel)
- Construcción del recorrido del usuario mediante consultas SQL.
- Cálculo de usuarios únicos y tasas de conversión por etapa.
- Identificación de los principales puntos de abandono durante el proceso de compra.

### 4. Análisis de retención por cohortes
- Agrupación de usuarios según su mes de registro.
- Cálculo de tasas de retención durante las semanas 1, 2 y 3.
- Evaluación del comportamiento y recurrencia de usuarios.

### 5. Experimentación y pruebas estadísticas A/B
- Comparación de las tasas de conversión entre grupos de control y tratamiento.
- Aplicación de una prueba Z para comparación de proporciones.
- Evaluación de significancia estadística para determinar el impacto de cambios en la interfaz de compra.

### 6. Visualización y Business Intelligence
- Desarrollo de un dashboard ejecutivo en Power BI.
- Creación de indicadores mediante medidas DAX.
- Implementación de filtros interactivos y análisis por categoría y producto.
- Construcción de una página de detalle con funcionalidad Drill-through.

## 📊 Principales resultados y hallazgos

### 💰 Rentabilidad del negocio
- **Revenue total:** 51,84 millones.
- **Costos calculados en Power BI:** 43,08 millones.
- **Profit estimado:** 8,76 millones.
- **Producto con mayor volumen de ventas:** Laptop-Gaming-16GB.

### 🛒 Embudo de conversión
- **Conversión final observada:** 80,04%.
- **Mayor pérdida entre etapas:** 958 usuarios, entre `begin_checkout` y `add_payment_info`.
- Se identificó una oportunidad de mejora en el proceso de pago.

### 🔄 Retención de usuarios
- Las tasas de retención semanal se situaron aproximadamente entre el 40% y el 44%.
- Las cohortes mostraron niveles de actividad relativamente estables durante las primeras tres semanas posteriores al registro.

### 🧪 Experimento A/B
- **Conversión del grupo control:** 15,69%.
- **Conversión del grupo tratamiento:** 16,29%.
- **P-value:** 0,4161.
- No se encontraron diferencias estadísticamente significativas entre las variantes.

### ⚠️ Consideraciones del análisis
Se identificaron valores extremos en las cantidades vendidas y limitaciones en la cobertura de costos del catálogo. Estos aspectos requieren especial atención al interpretar los indicadores financieros y el comportamiento de ventas.

## 💡 Recomendaciones de negocio

A partir de los resultados obtenidos, se identificaron las siguientes oportunidades de mejora:

### 1. Optimizar el proceso de checkout
Investigar las posibles causas de abandono entre las etapas `begin_checkout` y `add_payment_info`, evaluando aspectos como la facilidad de uso, los formularios y los métodos de pago disponibles.

### 2. Fortalecer la retención de usuarios
Implementar estrategias de fidelización y seguimiento durante las primeras semanas posteriores al registro, con el objetivo de incentivar la recurrencia y mejorar las tasas de retención.

### 3. Mejorar la calidad y trazabilidad de los datos
Revisar los pedidos con cantidades excepcionalmente altas y validar la cobertura de costos del catálogo para aumentar la confiabilidad de los indicadores financieros.

### 4. Continuar evaluando cambios mediante experimentos A/B
Realizar nuevas pruebas controladas antes de implementar modificaciones definitivas en la interfaz, considerando que el experimento analizado no mostró diferencias estadísticamente significativas.

## 📈 Dashboard interactivo en Power BI

Como parte del proyecto, se desarrolló un dashboard en Power BI para facilitar el seguimiento de indicadores financieros y la exploración del comportamiento de ventas.

### 📊 Dashboard 1: Overview Ejecutivo

Incluye:

- Indicadores principales: Revenue, Cost, Profit y Marketing Spend.
- Ticket promedio y cantidad promedio de productos por orden.
- Evolución mensual de ingresos y ganancias.
- Análisis de rentabilidad por categoría de producto.
- Filtros interactivos por país, categoría y período.

### 🔎 Dashboard 2: Detalle de Producto

Permite profundizar en los resultados mediante:

- Tabla detallada de pedidos, productos, cantidades, ingresos, costos y ganancias.
- Análisis de cantidad vendida por producto.
- Formato condicional para identificar resultados positivos y negativos.
- Funcionalidad Drill-through para explorar información específica por producto.
- Filtros para facilitar la exploración de los datos.
  
### 📸 Visualización de los dashboards

#### Dashboard 1: Overview Ejecutivo

![Dashboard Ejecutivo RappiPlus](images/dashboard_overview.png)

#### Dashboard 2: Detalle de Producto

![Dashboard Detalle Producto RappiPlus](images/dashboard_detalle_producto.png)
