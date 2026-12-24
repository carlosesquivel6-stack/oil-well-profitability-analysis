
# Análisis de rentabilidad y riesgo de pozos petroleros

## Descripción del proyecto

Este proyecto evalúa la rentabilidad y el riesgo financiero del desarrollo de pozos petroleros en tres regiones geográficas mediante Machine Learning y simulación estadística.

## Objetivo de negocio

Identificar la región más rentable para el desarrollo de 200 pozos petroleros, considerando:

- Presupuesto de inversión: 100 millones de dólares.
- Probabilidad máxima aceptable de pérdida: 2.5%.
- Selección de los 200 pozos con mayores reservas predichas.

## Datos

El proyecto utiliza tres conjuntos de datos proporcionados por TripleTen, cada uno con 100,000 observaciones.

## Metodología

1. Análisis exploratorio y revisión de la calidad de los datos.
2. Uso de regresión lineal para predecir las reservas petroleras.
3. Evaluación de los modelos mediante RMSE.
4. Análisis de ingresos y rentabilidad.
5. Simulación Bootstrap con 1,000 iteraciones.
6. Evaluación del riesgo financiero y selección de la región.

## Resultados

| Región | RMSE | Beneficio promedio simulado | Probabilidad de pérdida |
|---|---:|---:|---:|
| Región 1 | 37.58 | $3.96 M | 6.90% |
| Región 2 | 0.89 | $4.56 M | 1.50% |
| Región 3 | 40.03 | $4.04 M | 7.60% |

## Conclusiones

La región 2 fue seleccionada debido a que presentó el mayor beneficio promedio simulado y una probabilidad de pérdida inferior al límite máximo establecido del 2.5%.

Los resultados se basan en los datos y supuestos de un proyecto académico.

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Información del proyecto

- Autor: Carlos Esquivel Mendoza.
- Programa: Bootcamp de Data Science — TripleTen.
- Tipo de proyecto: Modelado predictivo y análisis de riesgo financiero.

## Instrucciones de ejecución

1. Descargar o clonar el repositorio.
2. Instalar las dependencias con el comando:

   `pip install -r requirements.txt`

3. Abrir el archivo `oil_well_analysis.ipynb`.
4. Ejecutar las celdas del notebook en orden.

