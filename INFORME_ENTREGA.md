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

[Comenta distribuciones y categorías si las hay.]

### Cuantitativas

[Interpreta centro, variabilidad y valores extremos, con unidades.]

## 6. Gráficos

[Incluye o referencia los gráficos del notebook y escribe una lectura de cada uno.]

## 7. Hallazgos principales

**Hallazgo 1:** [completar]  
**Hallazgo 2:** [completar]  
**Hallazgo 3:** [opcional]

## 8. Recomendación y límites

**Recomendación prudente:** [completar]  
**Limitaciones y datos que faltan:** [completar]

## 9. Control de versiones

[Resume brevemente qué avances has registrado y qué cambiarías en la siguiente iteración.]
