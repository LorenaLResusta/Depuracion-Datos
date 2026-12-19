---
title: "UD01 · Prácticas"
weight: 2
bookToc: true
---

# UD01 · Prácticas

{{< ra "RA1:a,b,c,d" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [1.1 Primer vistazo y perfilado](#práctica-11--primer-vistazo-y-perfilado) | Guiada | ●○○ | 2 | RA1: a, c |
| [1.2 Variable a variable](#práctica-12--variable-a-variable) | Guiada | ●○○ | 2 | RA1: c |
| [1.3 Relaciones y tiempo](#práctica-13--relaciones-y-tiempo) | Guiada | ●●○ | 2 | RA1: c |
| [1.4 Caza de errores](#práctica-14--caza-de-errores) | Autónoma | ●●○ | 2 | RA1: b |
| [1.5 Entidades, relaciones y volumetría](#práctica-15--entidades-relaciones-y-volumetría) | Autónoma | ●●○ | 1,5 | RA1: a, d |
| [Tarea del proyecto · La ficha del conjunto de datos](#tarea-del-proyecto--la-ficha-del-conjunto-de-datos) | Proyecto | ●●○ | 1,5 | RA1: a, b, c, d |
| **Total** | | | **11 h** | |

---

## Práctica 1.1 · Primer vistazo y perfilado

{{< practica num="1.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA1: a, c" teo="1.1 1.3" entorno="Python 3.12 · pandas · skrub · JupyterLab" entrega="cuadernos/p1_1-perfilado.ipynb + informes/perfil-*.html" >}}

{{< teoria "1.1" >}}

#### Objetivo

Identificar la naturaleza y la forma de almacenamiento de cada tabla de BiciTuria y la estructura y tipos de sus variables.

#### Desarrollo

{{% steps %}}

1. **Genera los datos** con errores y la copia de referencia, como se explica en el [entorno de trabajo](/guia/entorno/).
2. **Naturaleza.** Para cada fichero indica si es estructurado, semiestructurado o no estructurado; transversal, serie temporal o panel; si está etiquetado y si contiene datos personales.
3. **Lectura ingenua.** Lee cada tabla con `read_csv` o `read_json` sin opciones y anota `shape`, `dtypes` y `info()`. Marca las columnas cuyo tipo no es el que deberían tener y escribe por qué crees que pandas las ha leído así.
4. **Perfilado automático.** Genera con skrub un `TableReport` de `usuarios`, `viajes` e `incidencias` y guárdalos en HTML. Anota tres cosas que te sorprendan de cada uno.
5. **Almacenamiento.** Guarda las tres tablas en Parquet con los tipos corregidos que puedas sin limpiar (por ejemplo, `cp` como texto) y compara el tamaño y el tiempo de lectura con el CSV.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tabla con la naturaleza de cada fichero.
- [ ] Tipos leídos frente a tipos reales, con explicación.
- [ ] Tres informes de perfilado y sus observaciones.
- [ ] Comparación CSV frente a Parquet.

---

## Práctica 1.2 · Variable a variable

{{< practica num="1.2" tipo="Guiada" duracion="2 h" nivel="1" ra="RA1: c" teo="1.4 1.5" entorno="Python 3.12 · pandas · seaborn" entrega="cuadernos/p1_2-univariante.ipynb" >}}

{{< teoria "1.2" >}}

#### Objetivo

Aplicar técnicas exploratorias univariantes para conocer la distribución de cada variable.

#### Desarrollo

{{% steps %}}

1. **Numéricas.** Para `minutos`, `km`, `nacimiento`, `bicis` (ocupación) y `temp` (tiempo), calcula media, mediana, desviación, cuartiles, mínimo, máximo y asimetría. Explica en cada caso si la media representa bien a la variable.
2. **Histogramas y cajas.** Dibuja un histograma y una caja de cada una. Prueba a recortar o usar escala logarítmica en los minutos para ver la forma.
3. **Categóricas.** Tabla de frecuencias con `dropna=False` y gráfico de barras para `genero`, `abono`, `cp`, `canal` y `categoria`. ¿Cuántos valores distintos tiene cada una? ¿Cuántos deberían tener?
4. **Fechas.** Recuento de viajes por mes, día de la semana y hora. Recuento de altas de personas por año.
5. **Resumen.** Escribe para cada variable una frase con lo más importante que has visto.

{{% /steps %}}

#### Lista de comprobación

- [ ] Estadísticas de cinco variables numéricas interpretadas.
- [ ] Histogramas y cajas.
- [ ] Frecuencias de cinco categóricas con su cardinalidad esperada.
- [ ] Recuentos temporales y resumen por variable.

---

## Práctica 1.3 · Relaciones y tiempo

{{< practica num="1.3" tipo="Guiada" duracion="2 h" nivel="2" ra="RA1: c" teo="1.6" entorno="Python 3.12 · pandas · seaborn" entrega="cuadernos/p1_3-bivariante.ipynb" >}}

{{< teoria "1.3" >}}

#### Objetivo

Identificar relaciones entre variables y patrones temporales con técnicas exploratorias.

#### Desarrollo

{{% steps %}}

1. **Numéricas.** Dispersión de minutos frente a km con una muestra y correlaciones de Pearson y Spearman. ¿Por qué difieren?
2. **Numérica y categórica.** Minutos por tipo de abono y por hora del día con cajas y `groupby`.
3. **Categóricas.** Tabla cruzada de canal y categoría de los avisos, en recuentos y en proporciones por fila.
4. **Tiempo.** Mapa de calor de viajes por día de la semana y hora. Une los viajes con `tiempo.json` por la hora de inicio y compara los viajes por hora con y sin lluvia.
5. **Estaciones.** Para las 10 estaciones con sensor, dibuja la ocupación media por hora del día. ¿Qué estaciones se vacían por la mañana y cuáles por la tarde?
6. **Hipótesis.** Escribe tres relaciones que creas que ayudarán a predecir la demanda y una que parece una relación pero probablemente no lo sea.

{{% /steps %}}

#### Lista de comprobación

- [ ] Correlaciones calculadas e interpretadas.
- [ ] Comparaciones entre grupos.
- [ ] Tabla cruzada y patrones temporales.
- [ ] Tres hipótesis útiles y una relación engañosa.

---

## Práctica 1.4 · Caza de errores

{{< practica num="1.4" tipo="Autónoma" duracion="2 h" nivel="2" ra="RA1: b" teo="1.3 1.7" entorno="Python 3.12 · pandas" entrega="cuadernos/p1_4-errores.ipynb + informes/errores.csv" >}}

{{< teoria "1.4" >}}

#### Objetivo

Detectar datos incorrectamente introducidos, ausencia de valores, mala codificación de las variables y valores atípicos.

#### Desarrollo

{{% steps %}}

1. **Ausentes visibles y disfrazados.** Cuenta los `NaN` de cada columna y busca después vacíos disfrazados: cadenas vacías, `0` o `-1` donde no tienen sentido, `None` en el JSON.
2. **Incorrectos.** Escribe una regla por cada restricción del dominio que se te ocurra (minutos entre 1 y 720, nacimiento entre 1930 y 2010, estación existente, fin posterior al inicio…) y cuenta cuántas filas incumple cada una.
3. **Mala codificación.** Encuentra todas las grafías de `genero`, los códigos postales que no tienen 5 cifras, las fechas que no siguen el formato ISO y los textos de avisos con caracteres como «Ã».
4. **Atípicos.** Aplica la regla del IQR y la puntuación z a los minutos y los km. ¿Coinciden? ¿Cuáles son errores y cuáles casos raros pero posibles?
5. **Duplicados.** Cuenta los viajes y las lecturas de sensor repetidas.
6. **Registro.** Guarda en `informes/errores.csv` una fila por problema: tabla, columna, tipo de problema, regla, filas afectadas y ejemplo. Compara tus recuentos con la copia de referencia.

{{% /steps %}}

#### Lista de comprobación

- [ ] Ausentes visibles y disfrazados localizados.
- [ ] Reglas del dominio con recuentos.
- [ ] Problemas de codificación encontrados.
- [ ] Atípicos y duplicados, y registro de errores comparado con la referencia.

---

## Práctica 1.5 · Entidades, relaciones y volumetría

{{< practica num="1.5" tipo="Autónoma" duracion="1,5 h" nivel="2" ra="RA1: a, d" teo="1.1 1.2" entorno="Python 3.12 · pandas · Mermaid" entrega="informes/modelo-datos.md" >}}

{{< teoria "1.5" >}}

#### Objetivo

Identificar las entidades, sus volumetrías, relaciones y atributos para documentar el conjunto de datos.

#### Desarrollo

{{% steps %}}

1. **Diagrama.** Dibuja con Mermaid el diagrama entidad-relación de BiciTuria con todas las tablas, sus claves y la cardinalidad de cada relación.
2. **Granularidad y clave.** Para cada tabla, escribe qué representa una fila y comprueba si su clave es única.
3. **Integridad.** Calcula cuántos viajes apuntan a estaciones o personas inexistentes y cuántas estaciones y personas no aparecen en ningún viaje.
4. **Volumetría.** Filas, columnas, tamaño en disco y en memoria de cada tabla, y una estimación de cuánto ocuparía con cinco años y el triple de estaciones.
5. **Almacenamiento.** Propón dónde guardarías cada tabla en un proyecto real (ficheros, base de datos o lago) y justifícalo.

{{% /steps %}}

#### Lista de comprobación

- [ ] Diagrama entidad-relación con cardinalidades.
- [ ] Granularidad y claves comprobadas.
- [ ] Problemas de integridad cuantificados.
- [ ] Volumetría actual y estimada, y propuesta de almacenamiento.

---

## Tarea del proyecto · La ficha del conjunto de datos

{{< practica etiqueta="Proyecto" num="UD01" tipo="Proyecto" duracion="1,5 h" nivel="2" ra="RA1: a, b, c, d" teo="1.8" entorno="Markdown" entrega="informes/ficha-bicituria.md" >}}

{{< teoria "1.P" >}}

Escribe en `informes/ficha-bicituria.md` la ficha del conjunto de datos de BiciTuria siguiendo las secciones de la teoría (motivo, composición, recogida, preprocesado, usos, distribución y mantenimiento), con el diagrama de entidades, la volumetría de cada tabla, un **diccionario de datos** con todas las variables (nombre, descripción, tipo, unidades, valores permitidos y porcentaje de ausentes) y un resumen de los problemas detectados en la práctica 1.4. Esta ficha se irá completando en las unidades siguientes.
