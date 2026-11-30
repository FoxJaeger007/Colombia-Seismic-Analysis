# Colombia Seismic Analysis Dashboard

## Descripción del Proyecto

Proyecto de análisis de datos y Business Intelligence enfocado en el estudio de la actividad sísmica registrada en Colombia. El objetivo principal es identificar patrones espaciales, temporales y geológicos a partir de más de tres décadas de registros sísmicos mediante técnicas de análisis exploratorio de datos (EDA) en Python y visualización interactiva en Power BI.

## Vista Previa

![Panorama Sísmico Nacional](Images/dashboard_overview.png)

---

## Fuente de Datos

Datos obtenidos del **Servicio Geológico Colombiano (SGC)**.

Fuente oficial: https://www.sgc.gov.co/catalogo

[Catálogo de Sismos del SGC](https://www.sgc.gov.co/catalogo)

Consideraciones importantes:

- Los datos fueron utilizados exclusivamente con fines educativos y de construcción de portafolio profesional.
- Los archivos originales no se distribuyen dentro de este repositorio.
- Para reproducir el proyecto es necesario descargar nuevamente la información desde la fuente oficial del SGC.

---

## Objetivos

- Analizar la distribución geográfica de los eventos sísmicos en Colombia.
- Identificar las zonas con mayor actividad sísmica.
- Evaluar la distribución de magnitudes y profundidades.
- Analizar la evolución temporal de la actividad sísmica.
- Explorar la relación entre magnitud y profundidad.
- Construir un dashboard geoespacial e interactivo en Power BI.

---

## Dataset

**Catálogo Sísmico del Servicio Geológico Colombiano**

Características principales:

- 407.067 eventos sísmicos registrados.
- Periodo analizado: 1993–2026.
- 18 variables originales.
- Cobertura nacional y regiones cercanas.
- Variables geográficas, temporales y geológicas.

---

## Herramientas Utilizadas

### Análisis de Datos

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

### Análisis Geoespacial

- Folium
- DBSCAN (Scikit-Learn)

### Inteligencia de Negocio

- Power BI

### Documentación

- Jupyter Notebook
- Microsoft Excel

---

### Componentes desarrollados en Python

El notebook principal incluyó:

- Limpieza y transformación de variables.
- Clasificación de magnitudes mediante intervalos.
- Generación de variables derivadas para análisis temporal.
- Construcción de mapas de calor geoespaciales mediante Folium.
- Identificación de concentraciones sísmicas mediante DBSCAN.
- Análisis de relación entre magnitud y profundidad.
- Generación de datasets procesados para Power BI.

---

## Metodología

El proyecto fue desarrollado en las siguientes etapas:

1. Comprensión del fenómeno sísmico y definición de objetivos.
2. Exploración y limpieza del conjunto de datos.
3. Transformación de variables geográficas y temporales.
4. Análisis exploratorio de datos (EDA).
5. Identificación de patrones espaciales mediante mapas de calor y clustering DBSCAN.
6. Análisis temporal, de magnitud y profundidad.
7. Construcción del dashboard interactivo en Power BI.

---

## Principales Hallazgos

### Concentración espacial de eventos

La actividad sísmica no se distribuye uniformemente dentro del territorio analizado. Los mapas de calor y el análisis de clustering permitieron identificar concentraciones espaciales relevantes, especialmente en la región de Los Santos (Santander).

### Sismos de magnitud significativa

Los eventos de magnitud igual o superior a 5,0 aparecen de manera puntual a lo largo del periodo analizado y no evidencian una tendencia sostenida de crecimiento.

### Distribución de magnitudes

La actividad sísmica registrada está dominada por eventos de baja magnitud. Los microsismos y sismos muy menores representan la mayor parte del catálogo.

### Profundidad característica de los clústeres

Los principales clústeres espaciales presentan perfiles de profundidad claramente diferenciados, incluyendo grupos predominantemente superficiales y grupos predominantemente profundos.

### Relación magnitud-profundidad

La correlación global entre magnitud y profundidad es positiva pero débil (≈ 0,17), indicando que la profundidad por sí sola no explica la intensidad de los eventos registrados.

---

## Dashboard Power BI

El dashboard se construyó para abordar tres dimensiones principales del fenómeno sísmico.

### Página 1: Panorama Sísmico Nacional

- Eventos sísmicos registrados.
- Magnitud máxima observada.
- Profundidad máxima y promedio.
- Mapa nacional de actividad sísmica.
- Regiones con mayor actividad.
- Regiones con eventos de mayor magnitud.

![Página 1 - Panorama Sísmico Nacional](Images/dashboard_overview.png)

### Página 2: Evolución Temporal

- Evolución anual de eventos sísmicos.
- Magnitud máxima por año.
- Evolución por categorías de magnitud.
- Filtros temporales y por clasificación.

![Página 2 - Evolución Temporal](Images/dashboard_temporal.png)

### Página 3: Magnitud y Profundidad

- Distribución de magnitudes.
- Distribución de profundidades.
- Relación entre magnitud y profundidad.
- Interpretación de patrones geológicos.

![Página 3 - Magnitud y Profundidad](Images/dashboard_magnitude_depth.png)

---

## Reproducción del Proyecto

Los datos originales y los archivos procesados no se distribuyen dentro de este repositorio.

Para reproducir el análisis:

1. Descargar los datos desde la fuente oficial del Servicio Geológico Colombiano.
2. Ubicar el archivo descargado dentro de la carpeta `Data/Raw`.
3. Ejecutar el notebook `Colombia-Seismic-Analysis.ipynb`.
4. Generar automáticamente los archivos procesados utilizados por Power BI.

---

## Estructura del Proyecto

```text
Colombia-Seismic-Analysis
│
├── Data
│   ├── Raw
│   └── Processed
│
├── Images
│   ├── dashboard_magnitude_depth.png                   - Imagen Dashboard con frecuencia segun magnitud y profundidad  
│   ├── dashboard_overview.png                          - Imagen Dashboard principal con los kpis principales
│   └── dashboard_temporal.png                          - Imagen Dashboard con graficos temporales de sismos
├── Notebooks
│   └── Colombia-Seismic-Analysis.ipynb                 - Proyecto Python con la limpieza de datos
│
├── Power BI
│   └── Colombia-Seismic-Analysis.pbix                  - Proyecto en power Bi
│
├── README.md                                           - Archivo readme, de resumen del proyecto
├── LICENSE
└── .gitignore
```

---

## Conclusión

El proyecto permitió transformar un catálogo histórico de eventos sísmicos en un conjunto de indicadores espaciales, temporales y geológicos mediante técnicas de análisis de datos, visualización geoespacial y Business Intelligence.

Los resultados obtenidos permitieron identificar concentraciones espaciales relevantes, patrones de profundidad, distribuciones de magnitud y características temporales de la actividad sísmica registrada en Colombia.

---

## Autor

Andrés Elías Arias Varón

Proyecto desarrollado como parte del portafolio profesional de Analítica de Datos y Business Intelligence.