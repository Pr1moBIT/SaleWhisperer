# Predicción de Viviendas Vendidas

Este proyecto forma parte de los ejercicios prácticos en el área de aprendizaje supervisado en el **Máster en Data Science e Inteligencia Artificial** de Nuclio Digital School.

## Descripción

El objetivo es predecir qué viviendas, de una base de datos de inmuebles, se venderán próximamente. Para ello, se realiza un proceso completo de machine learning:

- Carga y exploración de datos
- Limpieza y preprocesamiento
- Ingeniería de variables
- Rebalanceo de clases
- Comparación de modelos supervisados
- Selección y entrenamiento del mejor modelo
- Evaluación y visualización de resultados
- Predicción y entrega de resultados ordenados por probabilidad de venta

## Estructura del proyecto
- `Viviendas.ipynb`: Notebook principal con todo el flujo de trabajo y comentarios explicativos.
- `DB viviendas.csv`: Base de datos de viviendas.
- `predecir_viviendas_vendidas.p`: Modelo entrenado y guardado.

## Observaciones
- El dataset contiene 7,000 observaciones (viviendas) con las que se ha trabajado.

## Uso
1. Ejecuta el notebook `Viviendas.ipynb` paso a paso.
2. El resultado final es un DataFrame con las viviendas que se prevé que se venderán, ordenadas de mayor a menor probabilidad.
3. Puedes exportar el resultado a CSV para su entrega.

## Autoría
Proyecto académico para Nuclio Digital School.
