---
title: "UD04 · Prácticas"
weight: 2
bookToc: true
---

# UD04 · Prácticas

{{< ra "RA3:c,d,e" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [4.1 Escalar y comparar](#práctica-41--escalar-y-comparar) | Guiada | ●○○ | 1,5 | RA3: d |
| [4.2 Codificar las categorías](#práctica-42--codificar-las-categorías) | Guiada | ●●○ | 1,5 | RA3: c |
| [4.3 Variables de calendario y retardos](#práctica-43--variables-de-calendario-y-retardos) | Guiada | ●●○ | 2 | RA3: c |
| [4.4 Medias móviles y ventanas deslizantes](#práctica-44--medias-móviles-y-ventanas-deslizantes) | Guiada | ●●○ | 1,5 | RA3: c, d |
| [4.5 El conjunto para agrupar personas](#práctica-45--el-conjunto-para-agrupar-personas) | Autónoma | ●●○ | 1,5 | RA3: c, d |
| [4.6 Particiones sin trampas](#práctica-46--particiones-sin-trampas) | Guiada | ●●○ | 2 | RA3: e |
| [Tarea del proyecto · Los conjuntos de entrenamiento](#tarea-del-proyecto--los-conjuntos-de-entrenamiento) | Proyecto | ●●● | 2 | RA3: c, d, e |
| **Total** | | | **12 h** | |

---

## Práctica 4.1 · Escalar y comparar

{{< practica num="4.1" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA3: d" teo="4.2 4.3" entorno="Python 3.12 · scikit-learn · seaborn" entrega="cuadernos/p4_1-escalado.ipynb" >}}

{{< teoria "4.1" >}}

#### Objetivo

Describir y aplicar la estandarización a media cero y desviación típica uno y el reescalado a un rango predefinido.

#### Desarrollo

{{% steps %}}

1. **A mano.** Estandariza y reescala a [0, 1] los minutos y los km con pandas, aplicando las fórmulas de la teoría. Comprueba media, desviación, mínimo y máximo.
2. **Con scikit-learn.** Repite con `StandardScaler`, `MinMaxScaler` y `RobustScaler` ajustados con un 80 % de los viajes y aplicados al 20 % restante. ¿Por qué el resultado del 20 % no tiene media exactamente 0?
3. **Atípicos.** Añade a una copia diez viajes de 5 000 minutos y repite. Dibuja las tres versiones y explica cuál resiste mejor.
4. **Forma.** Dibuja el histograma de los minutos antes y después de estandarizar. ¿Ha cambiado la forma? Compara con `log1p` y después estandarizar.
5. **Distancias.** Calcula la distancia entre dos personas con y sin escalar sus variables y explica la diferencia.

{{% /steps %}}

#### Lista de comprobación

- [ ] Fórmulas aplicadas a mano y comprobadas.
- [ ] Tres escaladores ajustados con el entrenamiento.
- [ ] Efecto de los atípicos explicado.
- [ ] Forma de la distribución y efecto sobre las distancias.

---

## Práctica 4.2 · Codificar las categorías

{{< practica num="4.2" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA3: c" teo="4.5" entorno="Python 3.12 · scikit-learn · skrub" entrega="cuadernos/p4_2-codificacion.ipynb" >}}

{{< teoria "4.2" >}}

#### Objetivo

Construir variables numéricas a partir de las categóricas según la técnica que se vaya a usar.

#### Desarrollo

{{% steps %}}

1. **One-hot** del barrio y del canal. ¿Cuántas columnas salen? Prueba `drop="first"` y explica cuándo conviene.
2. **Ordinal** del tipo de abono con el orden correcto. Prueba a codificar el barrio de forma ordinal y explica por qué no tiene sentido.
3. **Frecuencia** de la bici (cientos de valores): sustituye cada bici por su proporción de viajes.
4. **Por objetivo.** Con `TargetEncoder` de scikit-learn, codifica la estación de origen con la media de viajes por hora. Explica qué hace la validación cruzada interna para evitar la fuga.
5. **Categorías nuevas.** Simula una estación que no existía en el entrenamiento y comprueba qué hace cada codificador.

{{% /steps %}}

#### Lista de comprobación

- [ ] One-hot, ordinal, frecuencia y por objetivo aplicados.
- [ ] Justificación de cuándo usar cada una.
- [ ] Tratamiento de categorías desconocidas comprobado.

---

## Práctica 4.3 · Variables de calendario y retardos

{{< practica num="4.3" tipo="Guiada" duracion="2 h" nivel="2" ra="RA3: c" teo="4.4 4.6" entorno="Python 3.12 · pandas · NumPy" entrega="src/bicituria/limpieza/variables.py" >}}

{{< teoria "4.3" >}}

#### Objetivo

Construir un conjunto de datos depurado con variables sintéticas de tiempo según el diseño de un modelo de demanda.

#### Desarrollo

{{% steps %}}

1. **Rejilla completa.** A partir de los viajes limpios, crea una tabla con una fila por estación y hora de todo el año, con los viajes que salieron (0 si no salió ninguno). Comprueba que tiene 60 × 8 760 filas.
2. **Calendario.** Añade hora, día de la semana, mes, fin de semana, festivo (con una lista de festivos de Valencia que escribas tú) y codificación cíclica de hora y día.
3. **Tiempo.** Une la temperatura, la lluvia y el viento de cada hora.
4. **Retardos.** Añade los viajes de la misma estación 1, 24 y 168 horas antes.
5. **Estación.** Añade capacidad, barrio y si tiene sensor.
6. **Etiquetas.** Añade `viajes_siguiente_hora` (regresión) y, para las 10 estaciones con sensor, `vacia_siguiente_hora` (clasificación).
7. **Función.** Deja todo en `variables.py` como `construir_demanda(limpio) -> DataFrame` con una prueba que compruebe que no hay horas repetidas.

{{% /steps %}}

#### Lista de comprobación

- [ ] Rejilla completa de estaciones y horas.
- [ ] Variables de calendario, tiempo y estación.
- [ ] Retardos calculados por estación.
- [ ] Etiquetas y función probada.

---

## Práctica 4.4 · Medias móviles y ventanas deslizantes

{{< practica num="4.4" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA3: c, d" teo="4.7" entorno="Python 3.12 · pandas" entrega="src/bicituria/limpieza/variables.py" >}}

{{< teoria "4.4" >}}

#### Objetivo

Describir y calcular medias móviles con respecto a una ventana deslizante temporal sin introducir fugas.

#### Desarrollo

{{% steps %}}

1. **Ventanas.** Añade a la tabla de demanda la media de viajes de las 3, 24 y 168 horas anteriores, y la media de los 7 días anteriores a la misma hora, todo por estación.
2. **La trampa.** Calcula también la media de 24 horas **sin** `shift(1)`. Calcula la correlación de cada versión con la etiqueta. ¿Cuál es «demasiado buena»? Explica por qué.
3. **Exponencial.** Añade una media móvil exponencial con `ewm(halflife=24)` y compárala con la normal en un gráfico de una semana.
4. **Ocupación.** Para las estaciones con sensor, añade la ocupación media de las últimas 3 horas y la variación respecto a la hora anterior.
5. **Primeras horas.** ¿Cuántas filas quedan vacías al principio de cada estación? Decide si se eliminan o se imputan, y documenta la decisión.

{{% /steps %}}

#### Lista de comprobación

- [ ] Cuatro medias móviles por estación sin fuga.
- [ ] Demostración de la fuga con la versión incorrecta.
- [ ] Media exponencial comparada.
- [ ] Decisión sobre las filas iniciales.

---

## Práctica 4.5 · El conjunto para agrupar personas

{{< practica num="4.5" tipo="Autónoma" duracion="1,5 h" nivel="2" ra="RA3: c, d" teo="4.1 4.4" entorno="Python 3.12 · pandas · scikit-learn" entrega="cuadernos/p4_5-personas.ipynb" >}}

{{< teoria "4.5" >}}

#### Objetivo

Construir un conjunto depurado con variables sintéticas según las especificaciones de un modelo de agrupamiento.

#### Desarrollo

{{% steps %}}

1. **Agregados.** Para cada persona: viajes, minutos medianos, km medianos, proporción en hora punta, en fin de semana y con lluvia, estaciones distintas, días activos y antigüedad del abono.
2. **Transformar y escalar.** Aplica `log1p` a las variables con cola larga y estandariza todas.
3. **Comprobar.** Matriz de correlaciones de las variables finales: elimina una de cada pareja muy correlacionada.
4. **Prueba rápida.** Ejecuta K-medias con 4 grupos y describe cada grupo con las variables **sin** escalar. ¿Tienen sentido?
5. **Variables sensibles.** Comprueba cómo se reparten género y edad en cada grupo, aunque no se hayan usado para agrupar.

{{% /steps %}}

#### Lista de comprobación

- [ ] Variables agregadas por persona.
- [ ] Transformación y estandarización.
- [ ] Variables redundantes eliminadas.
- [ ] Grupos descritos y revisión de variables sensibles.

---

## Práctica 4.6 · Particiones sin trampas

{{< practica num="4.6" tipo="Guiada" duracion="2 h" nivel="2" ra="RA3: e" teo="4.8 4.9" entorno="Python 3.12 · scikit-learn" entrega="cuadernos/p4_6-particiones.ipynb" >}}

{{< teoria "4.6" >}}

#### Objetivo

Dividir el conjunto de datos depurado en particiones de entrenamiento, validación y test adecuadas a cada problema.

#### Desarrollo

{{% steps %}}

1. **Temporal.** Divide la tabla de demanda en entrenamiento (enero-agosto), validación (septiembre-octubre) y test (noviembre-diciembre). Comprueba que no se solapan y que las ventanas móviles de validación solo usan datos anteriores.
2. **Aleatoria frente a temporal.** Entrena un `HistGradientBoostingRegressor` con una partición aleatoria y con la temporal y compara el error en cada test. ¿Cuál es más honesto y por qué?
3. **Estratificada.** Para `vacia_siguiente_hora`, divide al azar con y sin `stratify` y compara la proporción de la clase positiva en cada partición.
4. **Por grupos.** Divide el conjunto de personas con `GroupShuffleSplit` y explica para qué pregunta tendría sentido.
5. **Validación cruzada temporal.** Dibuja con `TimeSeriesSplit(n_splits=5)` qué meses usa cada pliegue para entrenar y validar.
6. **Preparación sin fuga.** Mete el escalado y la imputación en una canalización y comprueba que se ajustan solo con el entrenamiento.

{{% /steps %}}

#### Lista de comprobación

- [ ] Partición temporal sin solapes.
- [ ] Comparación aleatoria frente a temporal explicada.
- [ ] Partición estratificada y por grupos.
- [ ] Validación cruzada temporal y canalización sin fuga.

---

## Tarea del proyecto · Los conjuntos de entrenamiento

{{< practica etiqueta="Proyecto" num="UD04" tipo="Proyecto" duracion="2 h" nivel="3" ra="RA3: c, d, e" teo="4.9 4.10" entorno="Python 3.12 · pandas · scikit-learn" entrega="src/bicituria/limpieza/variables.py y datos/modelo/" >}}

{{< teoria "4.P" >}}

Completa `variables.py` con una orden `uv run python -m bicituria.limpieza.variables` que, a partir de `datos/limpio/`, genere en `datos/modelo/` los dos conjuntos del módulo (demanda por estación y hora, y personas) ya divididos en entrenamiento, validación y test con una semilla fija, y guarde en `datos/modelo/preparacion.joblib` la canalización de preparación **sin ajustar**. Añade a la ficha del conjunto de datos una tabla con cada variable sintética (fórmula, ventana, técnica para la que se pensó y por qué no tiene fuga) y la descripción de las particiones. Es el punto de partida del módulo de Diseño y evaluación de modelos.
