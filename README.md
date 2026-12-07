![Flor Iris](https://cdn.shopify.com/s/files/1/0915/4078/3477/files/flor-iris.jpg)

**CURIOSIDAD**

Su nombre viene de Iris, la diosa griega del arcoíris y mensajera de los dioses.
_________________________________________________________________________________
# 🌸 Proyecto 01 · Control de calidad en un vivero

## 📌 Descripción del proyecto

Este proyecto consiste en realizar un **análisis exploratorio de datos (EDA)** sobre un conjunto de datos de flores Iris, con el objetivo de identificar patrones, describir sus características y documentar posibles diferencias entre especies.

El análisis se plantea desde la perspectiva de un vivero que necesita conocer mejor las características de las flores de su catálogo para organizar y documentar sus variedades.

No se pretende predecir ventas ni establecer relaciones comerciales, sino obtener conclusiones descriptivas a partir de los datos disponibles.

## 🎯 Objetivos

- Explorar y comprender la estructura del conjunto de datos.
- Identificar posibles problemas de calidad de los datos.
- Clasificar las variables según las escalas NOIR.
- Analizar frecuencias, medidas de tendencia central y dispersión.
- Detectar posibles valores atípicos.
- Representar visualmente las principales variables.
- Extraer conclusiones y recomendaciones basadas en los resultados.

## 📂 Dataset

Se utiliza el conocido conjunto de datos **Iris**, compuesto por 150 observaciones y 5 variables.

| Variable | Descripción |
|---|---|
| `Species` | Especie de la flor |
| `Sepal.Length` | Longitud del sépalo |
| `Sepal.Width` | Anchura del sépalo |
| `Petal.Length` | Longitud del pétalo |
| `Petal.Width` | Anchura del pétalo |

El conjunto de datos contiene tres especies:

- Setosa
- Versicolor
- Virginica

## 🛠️ Tecnologías utilizadas

- **Python**: lenguaje de programación.
- **Pandas**: manipulación y análisis de datos.
- **NumPy**: operaciones numéricas.
- **Matplotlib**: visualización de datos.
- **Seaborn**: creación de gráficos estadísticos.
- **Jupyter Notebook**: desarrollo y documentación del análisis.
- **Git y GitHub**: control de versiones y publicación del proyecto.

## 🔍 Análisis realizado

El proyecto se desarrolla en las siguientes etapas:

1. Definición del problema y unidad de observación.
2. Inspección inicial y revisión de la calidad de los datos.
3. Clasificación de variables mediante las escalas NOIR.
4. Análisis de variables cualitativas y frecuencias.
5. Cálculo de medidas de tendencia central.
6. Estudio de dispersión y detección de valores atípicos.
7. Representación gráfica e interpretación.
8. Elaboración de conclusiones y recomendaciones.

## 📊 Visualizaciones

Durante el análisis se han elaborado diferentes representaciones:

- Gráfico de barras para estudiar la distribución de las especies.
- Histograma para analizar la distribución de la longitud del sépalo.
- Diagrama de caja (*boxplot*) para estudiar la dispersión de la longitud del pétalo.
- Diagrama de dispersión para explorar la relación entre las medidas de los pétalos y diferenciar las especies.

## 💡 Principales conclusiones

- Las tres especies están representadas de forma equilibrada, con 50 observaciones cada una.
- Setosa presenta características de pétalos claramente diferenciadas respecto a las otras dos especies.
- Versicolor y Virginica muestran cierta proximidad y solapamiento en algunas medidas.
- La longitud y la anchura del pétalo presentan una relación positiva.
- El análisis demuestra la importancia de segmentar los datos por especie para evitar que los resultados globales oculten diferencias entre grupos.

## ⚠️ Limitaciones

Este análisis tiene un alcance exclusivamente descriptivo.

El conjunto de datos no incluye información sobre precios, demanda, ventas, costes o condiciones de cultivo. Por tanto, no permite realizar conclusiones comerciales ni establecer relaciones causales.

Los resultados deben interpretarse dentro del contexto y las características del dataset utilizado.

## 📁 Estructura del repositorio

```text
proyecto-01-control-calidad-vivero/
│
├── datos/
│   └── datos.csv
│
├── EDA IRIS.ipynb
├── CHECKLIST_INICIAL.md
├── INFORME_ENTREGA.md
├── PISTAS.md
├── UNIDAD_DIDACTICA.md
└── README.md
```

## Autora

**Jennifer**

Proyecto desarrollado como parte de mi formación en análisis de datos, con el objetivo de aplicar los fundamentos de Python, análisis exploratorio, estadística descriptiva y visualización de datos.

