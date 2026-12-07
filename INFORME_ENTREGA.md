# Informe individual — Control de calidad en un vivero

**Autor/a:** Jennifer López Díaz 
**Fecha:** 07/12/2026
**Versión de los datos:** `datos/datos.csv`

## 1. Problema de negocio

Nuestra misión no es vender flores ni predecir ventas. Es describir correctamente los datos y obtener conclusiones que puedan ayudar al vivero a documentar su catálogo.
El objetivo del análisis es estudiar las características físicas de tres especies de flores Iris (setosa, versicolor y virginica) mediante sus medidas de sépalos y pétalos, identificando diferencias entre especies y posibles observaciones inusuales.

## 2. Unidad de observación y alcance

Cada fila representa una observación correspondiente a una flor, con información sobre su especie y cuatro medidas físicas:

Sepal.Length: longitud del sépalo.

Sepal.Width: anchura del sépalo.

Petal.Length: longitud del pétalo.

Petal.Width: anchura del pétalo.

Species: especie de la flor.

El conjunto de datos contiene 150 observaciones y 5 variables.

El análisis se limita a las tres especies incluidas en el conjunto de datos: Setosa, Versicolor y Virginica.

Los resultados permiten describir las observaciones disponibles, pero no permiten establecer relaciones causales, predecir ventas ni generalizar automáticamente las conclusiones a todas las flores de esas especies.

## 3. Calidad de datos

Durante la inspección inicial se comprobó que el conjunto contiene 150 filas y 5 columnas, con cuatro variables numéricas y una variable categórica.

No se identificaron valores nulos.

Mediante el método del rango intercuartílico (IQR) se detectaron 4 posibles valores atípicos al analizar todas las especies juntas. Al realizar el análisis por especie, se identificaron 5.

Estos valores se consideran observaciones que requieren atención, pero no se clasifican automáticamente como errores.

## 4. Clasificación NOIR

|   Variable  | Escala NOIR |                 Justificación                |              Resumen apropiado                   |
|-------------|-------------|----------------------------------------------|--------------------------------------------------|
|Species      | Nominal     | Identifica especies sin orden natural.       | Frecuencias, porcentajes y moda.                 |
|Sepal.Length | Razón       | Es una medida de longitud con cero absoluto. | Media, mediana, moda, rango y desviación típica. |
|Sepal.Width  | Razón       | Es una medida de anchura con cero absoluto.  | Media, mediana, moda, rango y desviación típica. |
|Petal.Length | Razón       | Es una medida de longitud con cero absoluto. | Media, mediana, moda, rango y desviación típica. |
|Petal.Width  | Razón       | Es una medida de anchura con cero absoluto.  | Media, mediana, moda, rango y desviación típica. |

## 5. EDA univariante

### Cualitativas

La variable Species contiene tres categorías:
·Setosa
·Versicolor
·Virginica

La distribución está equilibrada, ya que las tres especies tienen el mismo número de observaciones. Ninguna categoría está sobrerrepresentada en el conjunto analizado.

### Cuantitativas

Se calcularon las medidas de tendencia central y dispersión de las cuatro variables numéricas:

·Sepal.Length.

·Sepal.Width.

·Petal.Length.

·Petal.Width.

Se observa que Petal.Length presenta la mayor diferencia entre media y mediana. Esto puede indicar una distribución influida por la existencia de grupos con medidas diferentes.

Setosa -> 1,46
Versicolor -> 4,26
Virginica -> 5,55

Esta comparación muestra diferencias importantes entre especies. Por ello, la media global no representa adecuadamente las características de cada grupo por separado.

Medidas de dispersión:
Petal.Length presenta la mayor dispersión global, mientras que Sepal.Width tiene el IQR más pequeño.

La detección de posibles valores atípicos mediante el método IQR identificó 4 observaciones en Sepal.Width al analizar el conjunto completo. Al segmentar por especie se detectaron 5 observaciones.

## 6. Gráficos

Se utilizaron representaciones gráficas para facilitar la interpretación de las variables y comparar las especies.

Gráfico de barras: distribución de especies

Muestra 50 observaciones para cada especie, confirmando que el conjunto está equilibrado.

Histograma: distribución de Sepal.Length

Representa la frecuencia de las longitudes de los sépalos. Las observaciones se concentran principalmente entre 4,8 y 6,5. La distribución presenta varios picos y no muestra una forma de campana claramente definida, posiblemente debido a la combinación de las tres especies.

Diagrama de cajas (boxplot)

Permite comparar la distribución de las medidas entre especies, observando medianas, dispersión y posibles valores atípicos.

Gráfico de dispersión (scatterplot)

Representa la relación entre longitud y anchura de los pétalos, diferenciando cada especie mediante colores. Se observa una relación positiva entre ambas medidas. Setosa forma un grupo claramente separado, mientras que Versicolor y Virginica presentan cierto solapamiento.

## 7. Hallazgos principales

**Hallazgo 1:** Las tres especies presentan una distribución equilibrada, con 50 observaciones cada una. Esto permite realizar comparaciones descriptivas entre los grupos sin que uno tenga mayor representación numérica que los demás.
**Hallazgo 2:** Existen diferencias importantes en la longitud media de los pétalos: Setosa presenta una media de 1,46, Versicolor de 4,26 y Virginica de 5,55. Esta variable resulta útil para describir las diferencias entre especies.  
**Hallazgo 3:** La longitud y la anchura de los pétalos muestran una relación positiva en el gráfico de dispersión. Setosa se distingue visualmente de las otras especies, mientras que Versicolor y Virginica presentan cierto solapamiento.

## 8. Recomendación y límites

**Recomendación prudente:** 

Se recomienda mantener un registro de las medidas separado por especie y utilizar estadísticas descriptivas y gráficos para documentar las características de cada grupo.

No es recomendable utilizar únicamente medias globales, ya que pueden ocultar diferencias importantes entre especies.

Los posibles valores atípicos deben revisarse antes de tomar decisiones sobre su eliminación, puesto que pueden representar variaciones naturales y no necesariamente errores de medición.

**Limitaciones y datos que faltan:** 

El análisis se limita a 150 observaciones y tres especies concretas. No se dispone de información adicional sobre condiciones de cultivo, ubicación, fecha de medición o características del entorno.

Además, el estudio es descriptivo y no permite establecer causas, predecir ventas ni generalizar automáticamente los resultados a otras poblaciones de flores.

## 9. Control de versiones

Se creó un repositorio independiente en GitHub para el proyecto, separado del repositorio original.


