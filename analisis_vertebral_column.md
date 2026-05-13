# Analisis Exploratorio y Definicion del Experimento

## Dataset

Se utilizara el dataset **Vertebral Column**, disponible en el repositorio UCI Machine Learning Repository:

<https://archive.ics.uci.edu/dataset/212/vertebral%2Bcolumn>

Este dataset contiene informacion biomecanica de pacientes ortopedicos. Cada paciente esta representado por seis variables numericas relacionadas con la columna vertebral y la pelvis:

- `pelvic_incidence`
- `pelvic_tilt`
- `lumbar_lordosis_angle`
- `sacral_slope`
- `pelvic_radius`
- `degree_spondylolisthesis`

La variable objetivo corresponde a la clase diagnostica del paciente.

Para este trabajo se considerara el problema de clasificacion multiclase con tres categorias:

- `Normal`
- `Disk Hernia`
- `Spondylolisthesis`

---

## 1. Analisis Exploratorio de Datos

### Tarea 1: Verificacion de datos nulos

La primera tarea del analisis exploratorio consiste en revisar si existen valores nulos o faltantes en el dataset.

Segun la informacion oficial del dataset, no existen valores perdidos en ninguna de las variables:

- `pelvic_incidence`
- `pelvic_tilt`
- `lumbar_lordosis_angle`
- `sacral_slope`
- `pelvic_radius`
- `degree_spondylolisthesis`
- `class`

Por lo tanto, no es necesario aplicar tecnicas de imputacion, eliminar registros ni realizar un tratamiento especial por datos nulos.

### Tarea 2: Revision del balance de clases

La segunda tarea consiste en revisar si la cantidad de datos por clase es igual o similar.

La distribucion original del dataset de tres clases es la siguiente:

| Clase | Cantidad |
|---|---:|
| Normal | 100 |
| Disk Hernia | 60 |
| Spondylolisthesis | 150 |

Se observa que el dataset esta desbalanceado. La clase con menor cantidad de registros es `Disk Hernia`, con 60 observaciones, mientras que la clase `Spondylolisthesis` tiene 150 observaciones.

Grafico de barras de la distribucion original:


Para trabajar con clases balanceadas, se propone realizar un submuestreo de las clases mayoritarias, dejando todas las clases con la misma cantidad de datos que la clase menor.

La distribucion balanceada quedaria de la siguiente manera:

| Clase | Cantidad balanceada |
|---|---:|
| Normal | 60 |
| Disk Hernia | 60 |
| Spondylolisthesis | 60 |

Luego del balanceo, el dataset final tendria 180 registros.




### Tarea 3: Estadisticas descriptivas de las variables

La tercera tarea del analisis exploratorio consiste en calcular estadisticas descriptivas para las seis variables numericas del dataset.

Se analizaran medidas como:

- Media
- Desviacion estandar
- Valor minimo
- Valor maximo
- Cuartiles

Este analisis permite conocer el comportamiento general de cada variable, identificar diferencias de escala entre atributos y detectar posibles valores extremos.

Las variables que se analizaran son:

- `pelvic_incidence`
- `pelvic_tilt`
- `lumbar_lordosis_angle`
- `sacral_slope`
- `pelvic_radius`
- `degree_spondylolisthesis`

Esta tarea es importante porque ayuda a comprender la distribucion de los datos antes de entrenar los modelos de clasificacion. Tambien permite decidir si sera necesario normalizar o estandarizar las variables, especialmente para modelos sensibles a la escala como K-Nearest Neighbors.

---

## 2. Definicion del Problema de Clasificacion

El problema consiste en clasificar pacientes ortopedicos segun caracteristicas biomecanicas de la columna vertebral y la pelvis.

Se propone usar la clasificacion multiclase con tres categorias:

- `Normal`
- `Disk Hernia`
- `Spondylolisthesis`

La entrada del modelo corresponde a las seis variables biomecanicas continuas del dataset. La salida del modelo corresponde a la clase diagnostica del paciente.

Formalmente, el objetivo es:

> Dado un conjunto de mediciones biomecanicas de un paciente, predecir si pertenece a la clase Normal, Disk Hernia o Spondylolisthesis.

---

## 3. Definicion del Experimento

### Dataset

Se utilizara el dataset **Vertebral Column** en su version de tres clases.

Despues del analisis exploratorio, se propone balancear el dataset mediante submuestreo, dejando 60 registros por cada clase.

El dataset final balanceado tendra:

- 180 registros en total.
- 6 variables predictoras.
- 1 variable objetivo multiclase.
- 3 clases con 60 registros cada una.

### Tipo de entrenamiento

Se utilizara entrenamiento supervisado para clasificacion multiclase.

Para evaluar los modelos, se aplicara **validacion cruzada**. Esta tecnica permite dividir el dataset en varias particiones o folds, entrenando y evaluando los modelos varias veces con distintas combinaciones de datos.

La validacion cruzada permite obtener una estimacion mas estable del rendimiento de los modelos, especialmente porque el dataset no es muy grande.

### Modelos a comparar

Se compararan tres modelos de clasificacion:

1. **K-Nearest Neighbors**

   Modelo basado en la cercania entre observaciones. Clasifica un nuevo caso segun las clases de sus vecinos mas cercanos.

   Como depende de distancias, requiere normalizacion o estandarizacion de las variables.

2. **Random Forest**

   Modelo basado en un conjunto de arboles de decision. Suele ser mas robusto que un unico arbol y puede capturar relaciones no lineales entre las variables.

   Ademas, permite analizar la importancia relativa de las variables predictoras.

3. **DummyClassifier**

   Modelo base o de referencia. No aprende patrones complejos de los datos, sino que realiza predicciones usando una estrategia simple, como predecir la clase mas frecuente.

   Se utilizara para comparar si los modelos reales superan un rendimiento minimo esperado.

### Preprocesamiento

Antes de entrenar los modelos, se realizaran los siguientes pasos:

- Verificar que no existan valores nulos.
- Balancear las clases mediante submuestreo.
- Separar las variables predictoras `X` y la variable objetivo `y`.
- Normalizar o estandarizar las variables para K-Nearest Neighbors.
- Aplicar validacion cruzada para evaluar el rendimiento de cada modelo.

### Metricas de comparacion

Como se trata de un problema de clasificacion multiclase, se utilizaran las siguientes metricas:

- **Accuracy**: mide el porcentaje total de predicciones correctas.
- **Precision macro**: mide la precision promedio considerando todas las clases por igual.
- **Recall macro**: mide la capacidad promedio del modelo para identificar correctamente cada clase.
- **F1-score macro**: combina precision y recall en una sola metrica, considerando todas las clases con el mismo peso.
- **Matriz de confusion**: permite observar en que clases el modelo se equivoca con mayor frecuencia.

La metrica principal propuesta sera **F1-score macro**, ya que permite evaluar el rendimiento del modelo considerando todas las clases por igual.

---

## Estado del trabajo

Con esto queda definido:

- El analisis exploratorio de datos con tres tareas.
- El problema de clasificacion.
- El experimento completo, incluyendo dataset, tipo de entrenamiento, modelos y metricas.

El siguiente paso sera esperar la aprobacion del profesor antes de continuar con la implementacion del experimento.
