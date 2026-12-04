# TP Regresión — Aprendizaje Automático 1

Trabajo práctico de la materia **Aprendizaje Automático 1** de la Tecnicatura Universitaria en Inteligencia Artificial (FCEIA - UNR).

**Objetivo:** predecir el valor mediano de las viviendas de cada barrio de Boston (`MEDV`, en miles de dólares) a partir de 13 características del barrio, usando regresión lineal múltiple, descenso del gradiente y modelos regularizados (Ridge, Lasso, ElasticNet).

## Resultados

Modelo elegido: **ElasticNet con alpha elegido por validación cruzada** (alpha 0,093, l1_ratio 0,1).

| | Train | Test | Test sin las 7 filas de ruido |
|---|---|---|---|
| RMSE (miles de USD) | 5,55 | 6,95 | **4,79** |
| R² | 0,65 | 0,42 | **0,68** |

El dataset trae 50 filas agregadas con valores al azar, que concentran todos los faltantes. A test le tocaron 7 de ellas y ningún modelo las puede predecir, por eso el R² de test completo baja a 0,42. Sobre barrios reales el modelo explica el 68% de la variación del precio, y no hay sobreajuste. El detalle está en las secciones 16 y 17 del notebook.

![Valor real vs predicho en test](../assets/tp1_real_vs_predicho.png)

## Integrantes

- Franco Esparza
- Franco Renna
- Leandro Picó

## Estructura del repositorio

| Archivo / carpeta | Contenido |
|---|---|
| `TP-regresion-AA1.ipynb` | **Notebook del TP.** Es el informe: análisis exploratorio, preprocesamiento, modelos y conclusiones |
| `house-prices-tp.csv` | Dataset (556 filas, 14 columnas) |
| `requirements.txt` | Librerías necesarias |

## Cómo ejecutarlo

```powershell
py -3.14 -m venv .entorno-aa1
.\.entorno-aa1\Scripts\python.exe -m pip install -r requirements.txt
```

Después se abre `TP-regresion-AA1.ipynb` en VS Code o Jupyter, se elige el kernel `.entorno-aa1` y se ejecutan todas las celdas.
