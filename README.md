# Data Science Agro — Análisis Exploratorio y Curado de Datos Agronómicos

Proyecto integrador desarrollado en el marco de la **Diplomatura en Ciencia de Datos, IA y sus Aplicaciones en Economía y Negocios** (Universidad Nacional de Córdoba — UNC).

Este repositorio documenta la **Primera Etapa** del proyecto: comprensión del problema de negocio, diagnóstico de calidad de datos, limpieza/curación, *feature engineering* y análisis exploratorio (EDA) sobre campañas agrícolas y variables meteorológicas.

---

## Objetivo de la Etapa 1

* Comprender en profundidad las variables agronómicas y climáticas disponibles y sus interrelaciones.
* Evaluar la calidad e integridad de los datos (nulos, duplicados, inconsistencias de dominio, unidades mezcladas y *outliers*).
* Aplicar técnicas de limpieza, normalización e imputación para obtener una **base curada** lista para la etapa de modelado predictivo.

---

## Datasets Analizados

El análisis integra dos fuentes de datos a lo largo de **10 campañas agronómicas**:

| Dataset | Dimensiones | Contenido principal |
| :--- | :---: | :--- |
| `lotes_agricolas.csv` | **3.406 filas × 18 columnas** | Lotes por establecimiento, provincia/departamento, campaña, cultivo, fechas de siembra/cosecha, superficie sembrada y cosechada, rendimiento, precio de venta (USD/ton) y calificación de cosecha. |
| `clima_mensual.csv` | **2.760 filas × 9 columnas** | Registros meteorológicos mensuales por estación climática: temperaturas, precipitaciones, humedad, heladas y eventos adversos (sequía, granizo, inundación). |

---

## Diagnóstico, Curación de Datos y Feature Engineering

Durante el análisis de calidad y saneamiento se detectaron y resolvieron anomalías críticas:

* **Normalización de entidades y categorías:**
  * Estandarización de cultivos a 4 clases principales: **Soja, Maíz, Trigo y Girasol**.
  * Normalización de provincias, departamentos, formatos de campaña y nombres de establecimientos (reduciendo **200 variantes manuales a 113** sobre 140 IDs).
* **Unificación de unidades de rendimiento:**
  * Se detectó una falsa distribución bimodal causada por la mezcla de **quintales y kilogramos**; se unificó toda la métrica a **`kg/ha`**.
* **Validación temporal e inconsistencias de dominio:**
  * **78 registros** con fecha de cosecha anterior a la siembra → identificados e imputados con criterio agronómico.
  * **722 valores nulos (21,2%)** en `rendimiento` y `clasificacion_cosecha` → analizados por causa raíz (lotes no cosechados vs. datos faltantes).
  * **35 registros** con precios de venta negativos y **103 registros** con superficie cosechada mayor a la sembrada → documentados y tratados para el análisis estadístico.
* **Feature Engineering:**
  * Construcción de variables derivadas de negocio y ciclo agrícola: duración del ciclo en días, producción total (toneladas), ingreso bruto por hectárea (`USD/ha`) y agregaciones climáticas por ciclo de cultivo.

---

## Principales Hallazgos del EDA

* **Productividad por cultivo:** El **Maíz** lidera con una mediana cercana a **6.800 kg/ha** (y la mayor dispersión), seguido por **Soja** (~2.800 kg/ha), **Trigo** (~2.700 kg/ha) y **Girasol** (~2.000 kg/ha, el más estable).
* **Impacto económico y regional:** El **Maíz** encabeza el ingreso bruto por hectárea en todas las provincias (destacando **Santa Fe** con ~3.000 USD/ha) y el volumen total acumulado (**La Pampa** supera el millón de toneladas).
* **Anomalía geográfica en el clima (hallazgo crítico):** Las curvas estacionales de temperatura media muestran máximos en **julio (~30 °C)** y mínimos en **enero (~14 °C)** en todas las provincias, evidenciando que los datos climáticos corresponden al **Hemisferio Norte** pese a estar etiquetados con provincias argentinas.
* **Correlaciones:** Fuerte asociación entre rendimiento e ingreso bruto (`0,88`) y referencia zonal (`0,87`), mientras que las variables climáticas acumuladas muestran baja correlación lineal directa con el rendimiento (sugiriendo relaciones no lineales o sensibilidad a la ventana temporal de eventos adversos).

---

## Visualizaciones Destacadas

### Distribución de rendimientos por cultivo (`kg/ha`)
![Rendimientos por cultivo](images/rendimientos_por_cultivo.png)

### Matriz de correlaciones (variables productivas, económicas y climáticas)
![Matriz de correlaciones](images/matriz_correlacion.png)

### Detección de anomalía estacional en temperatura media mensual
![Anomalía de temperatura mensual](images/anomalia_temperatura_mensual.png)

---

## Estructura del Repositorio

```text
data-science-agro/
├── notebooks/
│   └── 01_eda_y_curado_datos.ipynb   # Notebook completo de EDA, limpieza y visualizaciones
├── images/                           # Gráficos principales exportados del análisis
└── README.md
```

---

## Stack Tecnológico

* **Lenguaje y entorno:** Python, Google Colab / Jupyter Notebook
* **Análisis y manipulación de datos:** Pandas, NumPy, `fg-data-profiling`
* **Visualización y mapas:** Matplotlib, Seaborn, Folium

---

## Próximos Pasos (Etapa 2 — En curso)

* Definición de estrategia final frente a la anomalía climática detectada.
* Entrenamiento y evaluación de modelos predictivos de rendimiento / clasificación de cosecha sobre la base curada.

---

## Equipo (Grupo 5)

Trabajo colaborativo desarrollado en conjunto por:
* **Francisco Daher**
* **Selene Saad**
* **Santiago Sanchez**
* **Ignacio Travaglino**
* **Zoé Uanini Toledo**
