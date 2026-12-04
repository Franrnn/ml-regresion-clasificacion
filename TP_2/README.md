# Predicción de lluvia en Australia

Trabajo práctico de clasificación de la materia Aprendizaje Automático 1 (Tecnicatura Universitaria en Inteligencia Artificial, FCEIA, UNR).

El objetivo es predecir a las 23:59 de cada día si al día siguiente va a llover en 49 ciudades de Australia, a partir de las mediciones meteorológicas de ese día. El desarrollo completo, con el análisis y las conclusiones, está en el notebook. El modelo elegido se puede usar sin el notebook, dentro de un contenedor de Docker (carpeta `docker/`).

## Resultados

Comparamos los modelos con la AUC PR en test (2016-2017). Un modelo que no aprende nada da 0,229.

| Modelo | AUC PR | AUC ROC | F1 |
|---|---|---|---|
| Regresión logística optimizada | 0,687 | 0,859 | 0,624 |
| LightGBM (PyCaret) | 0,737 | 0,881 | 0,662 |
| Red neuronal base | 0,730 | 0,878 | 0,657 |
| **Red neuronal optimizada (Optuna)** | **0,740** | **0,884** | **0,665** |

La red elegida detecta el 70% de las lluvias (recall 0,696), y el 64% de sus alarmas son lluvias reales (precision 0,636). En la comparación con el mismo recall que la logística, los modelos no lineales detectan más lluvias y dan menos falsas alarmas a la vez. Con SHAP vimos que la red se apoya en las mismas variables principales que la logística: la presión, la humedad de la tarde, las ráfagas y las horas de sol.

![Curvas precision-recall en test](../assets/tp2_curvas_precision_recall.png)

## Integrantes

- Franco Esparza
- Franco Renna
- Leandro Picó

## Estructura

```
├── TP-clasificacion-AA1.ipynb   # notebook con el desarrollo y las conclusiones
├── weatherAUS_2026C2.csv        # dataset
├── requirements.txt             # librerías necesarias para el notebook
├── docker/                      # modelo elegido listo para usar con Docker (ver docker/README.md)
└── README.md
```

## Cómo ejecutar el notebook

Se usó **Python 3.11**, porque PyCaret 3.3.2 no funciona con versiones más nuevas. Todos los comandos se ejecutan desde la carpeta del proyecto, donde tienen que estar el notebook y el dataset.

1. Crear el entorno virtual con Python 3.11. En Windows, con el lanzador `py`:

```bash
py -3.11 -m venv .venv
```

En Linux o macOS:

```bash
python3.11 -m venv .venv
```

2. Activarlo.

En Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

En Linux o macOS:

```bash
source .venv/bin/activate
```

3. Instalar las librerías:

```bash
pip install -r requirements.txt
```

4. Abrir el notebook y ejecutar todas las celdas (Kernel > Restart Kernel and Run All Cells):

```bash
jupyter notebook TP-clasificacion-AA1.ipynb
```

La ejecución completa tarda unos 20 minutos. Las partes más lentas son la imputación con KNN, la búsqueda de hiperparámetros de la red y su explicación con SHAP. La sección 30 vuelve a generar `docker/modelo.joblib` y `docker/lluvia_ejemplo.csv`.

## Cómo ejecutar el Docker

El modelo elegido (la red neuronal optimizada) está listo para usar en la carpeta `docker/`, con todo lo que necesita para predecir sin el notebook y sin conexión a internet. Hace falta tener Docker instalado y abierto, y una terminal de bash (en Windows, Git Bash). Desde la carpeta `docker/`:

```bash
./ejecutar.sh lluvia_ejemplo.csv predicciones.csv
```

El script arma la imagen (`docker build`) y corre el contenedor (`docker run`) con el CSV de entrada, que tiene que tener las columnas originales del dataset y estar en esa carpeta. El resultado, `predicciones.csv`, es el mismo CSV con la probabilidad de lluvia de cada día (`prob_lluvia`) y la predicción (`llueve_manana`). El detalle de los dos comandos y del formato de entrada está en `docker/README.md`.
