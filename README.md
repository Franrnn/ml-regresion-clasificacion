# Aprendizaje Automático: regresión y clasificación

Dos proyectos completos de machine learning, desde el análisis de los datos crudos hasta un modelo listo para usar en un contenedor de Docker. Los hicimos como trabajos prácticos de **Aprendizaje Automático 1** en la Tecnicatura Universitaria en Inteligencia Artificial (FCEIA, UNR).

**Equipo:** Franco Esparza · Leandro Picó · Franco Renna

## Proyectos

| Proyecto | Problema | Modelo final | Resultado |
|---|---|---|---|
| [**Precio de viviendas**](TP_1/) (regresión) | Predecir el valor mediano de las viviendas de cada barrio de Boston a partir de 13 características | ElasticNet con alpha elegido por validación cruzada | Sobre barrios reales: **R² 0,68** y error típico (RMSE) de **4,8 mil dólares**, sin sobreajuste (R² 0,65 en train) |
| [**Lluvia en Australia**](TP_2/) (clasificación) | Predecir a las 23:59 si mañana va a llover en 49 ciudades, con 142.000 registros meteorológicos diarios | Red neuronal (Keras) optimizada con Optuna | **AUC PR 0,740** en test, contra 0,687 de la regresión logística y 0,229 de un modelo que no aprende nada. Detecta el **70% de las lluvias**, y el **64% de sus alarmas** son lluvias reales. Funciona dentro de un contenedor de Docker |

> **Sobre el R² del TP1.** El dataset trae 50 filas agregadas con valores al azar, que detectamos en el análisis exploratorio. A test le tocaron 7 de esas filas, y ningún modelo las puede predecir. Con ellas el R² de test baja a 0,42. Por eso reportamos las dos cifras.

## Lo más destacado

### TP1: regresión

- **Detectamos ruido en los datos.** Las 506 filas completas son el dataset original. Las otras 50 tienen todos los faltantes, valores imposibles (índices con decimales) y correlaciones invertidas.
- **Imputación con KNN elegida midiendo.** Escondimos valores conocidos y comparamos los métodos: KNN imputa un 44% mejor que la mediana.
- **Sin fuga de datos.** El split train/validación/test se hace antes de imputar y escalar, y todo lo que aprende de los datos se ajusta solo con train.
- **Descenso del gradiente a mano.** Implementamos las variantes batch, estocástica y mini-batch, con curvas de error por época y un barrido de learning rate. Las tres llegan a la misma solución que `LinearRegression`.
- **Regularización.** Probamos Ridge, Lasso y ElasticNet, con alpha elegido por validación cruzada de 5 folds.

### TP2: clasificación

- **Fuga del target detectada.** `RainfallTomorrow` es la lluvia de mañana, así que la eliminamos.
- **División por fecha.** Train hasta 2014, validación 2015 y test 2016-2017, para evaluar como si el modelo se usara en el futuro. La validación cruzada respeta el orden temporal, con folds por año.
- **Ingeniería de variables.** Codificamos la ciudad con latitud y longitud, y el mes y la dirección del viento de forma cíclica, con seno y coseno. Así pasamos de 121 columnas a 27.
- **El umbral también se elige.** Con el umbral elegido en validación, la logística pasa de detectar el 52% de las lluvias al 72%.
- **Comparación justa.** Comparamos los modelos con una sola métrica (AUC PR) y además con el mismo recall. La red y LightGBM ganan en los dos tipos de error a la vez: detectan más lluvias y dan menos falsas alarmas.
- **Explicabilidad con SHAP.** La logística y la red se apoyan en las mismas variables: la presión, la humedad de la tarde, las ráfagas y las horas de sol.
- **Despliegue con Docker.** `inferencia.py` carga el modelo y repite el preprocesamiento sin reajustar nada. Da las mismas probabilidades que el notebook, con una diferencia máxima de 1e-08.

## Figuras

| | |
|---|---|
| ![Valor real vs predicho](assets/tp1_real_vs_predicho.png) | ![Curvas precision-recall](assets/tp2_curvas_precision_recall.png) |
| **TP1.** Real contra predicho en test. Las filas con faltantes (en naranja) son las de ruido, que quedan lejos de la diagonal. El modelo subestima los barrios topeados en 50. | **TP2.** Curvas precision-recall en test. Los modelos no lineales (red y LightGBM) quedan por encima de la logística en todo el recorrido. |
| ![RMSE por modelo](assets/tp1_rmse_por_modelo.png) | ![Importancia SHAP](assets/tp2_importancia_shap_red.png) |
| **TP1.** RMSE de los diez modelos. En train empatan, y en test ganan los regularizados con alpha por validación cruzada. | **TP2.** Importancia de cada variable en la red, medida con SHAP. |

## Stack

Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · PyCaret · TensorFlow/Keras · Optuna · SHAP · Docker

## Estructura

```
├── TP_1/                         regresión
│   ├── TP-regresion-AA1.ipynb    informe completo: EDA, modelos y conclusiones
│   ├── house-prices-tp.csv
│   └── requirements.txt
├── TP_2/                         clasificación
│   ├── TP-clasificacion-AA1.ipynb
│   ├── weatherAUS_2026C2.csv
│   ├── requirements.txt
│   └── docker/                   modelo final listo para usar (Dockerfile, inferencia.py, ejecutar.sh)
└── assets/                       figuras de este README
```

El desarrollo completo, con cada decisión justificada con una métrica o un gráfico, está en el notebook de cada proyecto: [TP1](TP_1/TP-regresion-AA1.ipynb) y [TP2](TP_2/TP-clasificacion-AA1.ipynb). Cada carpeta tiene su README con las instrucciones para ejecutarlo. Para el modelo en Docker, ver [TP_2/docker/README.md](TP_2/docker/README.md).
