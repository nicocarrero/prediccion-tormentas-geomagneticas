# Predicción de tormentas geomagnéticas con datos de la NASA

[Read in English](README.en.md)

¿Qué eyecciones solares provocan tormentas geomagnéticas? Este proyecto construye un modelo de clasificación que prioriza qué eyecciones de masa coronal (CME) conviene revisar primero, con datos públicos de la API DONKI de la NASA. Recorre las seis fases de CRISP-DM, desde la construcción del dataset hasta un dashboard publicado.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nicocarrero/prediccion-tormentas-geomagneticas/blob/main/prediccion_tormentas_geomagneticas.ipynb)
[![Dashboard](https://img.shields.io/badge/Dashboard-en%20vivo-ff7a1a)](https://tormentassolares.netlify.app)

![Dashboard: portada](docs/01_dashboard_portada.png)

## Resultado

Sobre el conjunto de test (las 1.990 CMEs más recientes, que el modelo nunca vio ni usó para elegir el modelo o el umbral):

| | Resultado |
|---|---|
| Tormentas detectadas | **27 de 28 (96 %)** |
| CMEs que hay que revisar | **7,3 %** (145 de 1.990) |
| Mejora frente a elegir al azar | **13,2×** (precisión 0,186 contra 0,014) |
| Meta de éxito | recall ≥ 85 % con alertas ≤ 15 % de las CMEs: **cumplida** |

El modelo no pretende acertar cada caso, sino **reducir el universo de observación**: marca el ~7 % de CMEs a mirar primero. La precisión es baja a propósito (las tormentas son el 1,4 % de las CMEs, así que detectar casi todas implica aceptar falsas alarmas), y se priorizó el *recall* porque no detectar una tormenta cuesta más que una falsa alarma.

![Modelo frente al azar](docs/06_modelo_vs_azar.png)

## El dataset no existía: se construyó

No hay una tabla lista para modelar. Se armó cruzando dos endpoints de la API pública [DONKI](https://ccmc.gsfc.nasa.gov/DONKI/api/):

- `/CME`: cada eyección (fecha, velocidad, ancho, origen en el Sol).
- `/GST`: cada tormenta geomagnética (índice Kp y las CMEs que la causaron).

Período 2012–2026, que cubre los ciclos solares 24 y 25. La variable objetivo es `tormenta` (1 si la CME provocó una tormenta con Kp ≥ 5). De las 188 tormentas registradas, 92 no tienen una CME vinculada (por ejemplo, las causadas por viento solar rápido), así que no generan casos positivos.

## Cómo se evitó el *data leakage*

- **Separación por fecha** (60 % train, 20 % validación, 20 % test), no al azar: el modelo predice CMEs futuras, y mezcladas al azar vería en el entrenamiento eventos casi idénticos a los que después tiene que predecir.
- **EDA, ajustes y normalización solo con train.**
- Se descartaron los endpoints de eventos posteriores a la CME y `kp_max` (es el resultado de la tormenta).
- Los hiperparámetros se ajustaron con `TimeSeriesSplit`, para que cada pliegue entrene con el pasado y valide con el futuro.

## Modelos y decisión

Se compararon regresión logística, Random Forest y Gradient Boosting, ajustados con `RandomizedSearchCV`. Para compararlos en igualdad de condiciones, el umbral de cada uno es el más alto que mantiene un recall ≥ 85 % en validación. Con solo 26 tormentas en validación, las diferencias entre modelos caían dentro del ruido, así que se aplicó una **regla de parsimonia**: se elige la regresión logística salvo que otro modelo reduzca las alertas en 3 puntos o más.

La decisión se confirmó en test:

| Modelo | Recall en validación | Recall en test | CMEs en alerta |
|---|:---:|:---:|:---:|
| **Regresión logística** | 0,885 | **0,964** | 7,3 % |
| Random Forest | 0,885 | 0,821 | 4,7 % |
| Gradient Boosting | 0,885 | 0,750 | 4,4 % |

Los modelos de árboles tienen algo más de precisión, pero no sostienen el recall en datos nuevos.

## Qué hace peligrosa a una CME

Según la importancia por permutación, pesan sobre todo **hacia dónde apunta** (`ang_dist_tierra`) y **qué tan ancha es** (`angulo`). La velocidad aporta poco una vez que se conoce la dirección, porque comparten información. Coincide con el análisis exploratorio: una CME rápida que no apunta a la Tierra no causa tormenta.

![Importancia de las variables](docs/07_importancia_variables.png)

## Dashboard

El entregable es un dashboard web estático, [tormentassolares.netlify.app](https://tormentassolares.netlify.app), para explorar el conjunto de test: una mesa del analista con el puntaje de riesgo de cada CME, un simulador del umbral y una galería de gráficos. Los puntajes se calcularon en el notebook y quedan incrustados en la página.

![Dashboard: mesa del analista](docs/02_dashboard_mesa_analista.png)

## Limitaciones

- **Falta el campo magnético (Bz).** Es una variable clave, pero solo se mide 30 a 60 minutos antes del impacto. Sin ella, las CMEs rápidas y frontales inofensivas no se distinguen de las peligrosas, y las falsas alarmas son inevitables con estos datos.
- **Pocas tormentas en validación y test (26 y 28).** Las métricas son volátiles: una sola tormenta mueve el recall unos 4 puntos. Las diferencias menores entre modelos no deben sobreinterpretarse.
- **Dependencia de registros humanos.** Las etiquetas provienen de análisis manuales, y en el 4 % de las CMEs que no tienen un único análisis marcado como el más preciso se usó el primero disponible.
- **Probabilidades no calibradas.** `class_weight` altera la probabilidad real, así que el puntaje sirve para ordenar CMEs, no como probabilidad.
- **Variable `loc_conocida`.** Es la segunda más importante: indica si el catálogo registra la ubicación de origen de la CME. Podría reflejar cómo se cataloga el evento más que un efecto físico, por lo que conviene revisarla antes de un uso real.

Es una herramienta exploratoria que complementa, pero no reemplaza, los pronósticos oficiales.

## Plan de mantenimiento (para un uso real)

Servir el modelo con una API o por lotes para puntuar CMEs nuevas, registrar puntajes y alertas, recalcular el recall al confirmarse cada tormenta y reentrenar si baja del 85 % o cambia el comportamiento de las variables con el ciclo solar. El detalle está en la Fase 6 del notebook.

## Cómo ejecutarlo

1. Abrí el notebook en Colab con el botón de arriba.
2. Ejecutá las celdas en orden. Los datos de la API de DONKI se leen desde el repositorio [`donki-data`](https://github.com/nicocarrero/donki-data), así que no hace falta ninguna clave ni cuenta.

## Stack

Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Google Colab · metodología CRISP-DM · dashboard estático en HTML (Netlify)

## Fuente de datos

NASA, Community Coordinated Modeling Center (CCMC). *DONKI: Space Weather Database Of Notifications, Knowledge, Information*, API pública.
