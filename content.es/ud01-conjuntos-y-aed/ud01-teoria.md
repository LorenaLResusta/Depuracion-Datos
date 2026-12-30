---
title: "UD01 · Teoría"
weight: 1
bookToc: true
---

# UD01 · Conjuntos de datos y análisis exploratorio

## Resumen del tema

Antes de limpiar nada ni de entrenar ningún modelo hay que **conocer los datos**: de dónde vienen, qué representa cada fila, qué tipo tiene cada columna, cómo se relacionan las tablas y qué está mal. Esa primera mirada sistemática se llama **{{< g "aed" "análisis exploratorio de datos" >}}** (AED). En esta unidad aprendes dónde y cómo se guardan los conjuntos de datos, los tipos de variables, la estadística descriptiva imprescindible, los gráficos que más ayudan y cómo detectar errores, ausentes y atípicos. Terminas documentándolo todo en una ficha del conjunto de datos.

{{< ra "RA1:a,b,c,d" >}}

> [!TIP]
> **Desde cero.** Imagina que heredas el armario de alguien: antes de ordenarlo, lo abres, miras qué hay, cuántas cosas de cada tipo, qué está roto y qué no es de tu talla. El AED es eso con una tabla: abrirla, contar, medir, dibujar y apuntar lo que hay, sin cambiar todavía nada.

### Objetivos de aprendizaje

- Describir cómo se almacenan los conjuntos de datos e identificar su naturaleza.
- Identificar entidades, relaciones, volumetrías y atributos de un conjunto de datos.
- Distinguir los tipos de variables y su representación en pandas.
- Calcular e interpretar la estadística descriptiva básica.
- Explorar variables una a una y por parejas con estadísticas y gráficos.
- Detectar datos incorrectos, ausentes, mal codificados y atípicos.
- Documentar un conjunto de datos con una ficha y un diccionario de datos.

---

## 1. Dónde viven los conjuntos de datos

Un **{{< g "conjunto_datos" "conjunto de datos" >}}** (*dataset*) para aprendizaje automático suele ser una o varias tablas en las que cada fila es un **ejemplo** y cada columna, un **{{< g "atributo" "atributo" >}}**. Se puede almacenar de muchas formas, y la forma condiciona cómo se explora:

| Almacenamiento | Ejemplos | Ventajas | Inconvenientes |
|---|---|---|---|
| Ficheros de texto | CSV, JSON, JSON Lines | universales, legibles | sin tipos, lentos y grandes |
| Ficheros binarios en columnas | Parquet, Feather/Arrow | tipos, compresión, lectura rápida de algunas columnas | no se leen con un editor |
| Bases de datos relacionales | PostgreSQL, SQLite | integridad, consultas, varios usuarios | hay que extraer para analizar fuera |
| Almacenes y lagos de datos | un almacén en estrella, carpetas de Parquet en S3 | todo el histórico en un sitio | requieren infraestructura |
| Repositorios públicos | Kaggle, UCI, Hugging Face Datasets, datos.gob.es | listos para usar, con documentación | hay que comprobar licencia, origen y calidad |

En BiciTuria partes de los ficheros que genera `bicituria.py` (o del almacén que construiste en [Extracción, transformación y carga](https://lorenalresusta.github.io/ETL-Datos/)) y guardarás tus resultados en **Parquet**, que conserva los tipos: una fecha sigue siendo una fecha al volver a leerla.

Además del almacenamiento, hay que identificar la **naturaleza** del conjunto:

- **Estructurado** (tablas), **semiestructurado** (JSON con campos variables) o **no estructurado** (textos de los avisos, imágenes).
- **Transversal** (una foto de muchas personas en un momento), **serie temporal** (una variable medida a lo largo del tiempo, como la ocupación horaria) o **panel** (muchas series a la vez: la ocupación de cada estación cada hora).
- **Etiquetado** (cada ejemplo trae la respuesta que queremos predecir, como la categoría de un aviso) o **sin etiquetar**.
- **Con datos personales** o sin ellos: condiciona quién puede verlo y qué se puede hacer (RGPD).

{{< practicas "1.1" >}}

## 2. Entidades, relaciones y volumetría

Un conjunto de datos describe **entidades** (estaciones, personas, viajes, avisos) unidas por **relaciones**. Dibujarlas es lo primero que se hace con un conjunto de varias tablas:

```mermaid
erDiagram
    ESTACION ||--o{ VIAJE : "origen / destino"
    USUARIO ||--o{ VIAJE : realiza
    ESTACION ||--o{ OCUPACION : "lectura horaria"
    ESTACION ||--o{ INCIDENCIA : "aviso en"
    TIEMPO ||--o{ VIAJE : "hora de inicio"
```

Para cada entidad se anota:

- La **granularidad**: qué es exactamente una fila (un viaje, una persona, una estación en una hora). Mezclar granularidades es una fuente clásica de errores: sumar los minutos después de unir viajes con lecturas horarias los multiplica.
- La **clave**: qué columna o combinación identifica cada fila (`id`; `estacion` + `ts`). Si una clave se repite, hay duplicados.
- La **{{< g "volumetria" "volumetría" >}}**: filas, columnas, tamaño en disco y en memoria, y cuánto crece (90 000 viajes al año; 24 lecturas al día por estación con sensor).
- Las **relaciones** y su **integridad**: ¿todas las estaciones de los viajes existen en el catálogo? ¿todas las personas de los viajes existen en usuarios?

```python
import pandas as pd

viajes = pd.read_csv("datos/bruto/viajes.csv")
estaciones = pd.read_csv("datos/bruto/estaciones.csv")
print(viajes.shape, viajes.memory_usage(deep=True).sum() / 1e6, "MB")
huerfanos = ~viajes["origen"].isin(estaciones["id"])
print(huerfanos.sum(), "viajes con una estación de origen que no existe")
```

{{< practicas "1.2" >}}

## 3. Tipos de variables y cómo los ve pandas

El tipo de una variable decide qué estadísticas y qué gráficos tienen sentido, y cómo la tratará después un modelo:

| Tipo | Subtipo | Ejemplo en BiciTuria | En pandas |
|---|---|---|---|
| **{{< g "numerica" "Numérica" >}}** | continua | minutos, km, temperatura | `float64` |
| | discreta | bicis libres, número de viajes | `int64` (o `Int64` si admite ausentes) |
| **{{< g "categorica" "Categórica" >}}** | nominal | barrio, canal del aviso, género | `object`, `string` o `category` |
| | ordinal | tipo de abono (ocasional < mensual < anual) | `category` ordenada |
| Fecha y hora | | inicio del viaje, alta | `datetime64` |
| Texto libre | | texto del aviso | `string` |
| Identificador | | id de viaje, bici, código postal | texto, aunque parezca un número |

Un identificador o un código postal **no es una variable numérica** aunque esté formado por cifras: no tiene sentido sumarlo ni calcular su media. Otro concepto útil es la **{{< g "cardinalidad" "cardinalidad" >}}** (número de valores distintos): el canal del aviso tiene 4; la bici, cientos; el código postal, decenas.

`df.dtypes` y `df.info()` dicen cómo **ha interpretado** pandas cada columna, que no siempre es lo que la columna **es**. Las discrepancias son la primera pista de una **mala codificación**:

- Una columna numérica que pandas lee como `object` contiene algún texto: un `"N/D"`, una coma decimal, un espacio.
- Una fecha leída como `object` tiene formatos mezclados.
- Un entero leído como `float64` tiene ausentes (`NaN` es un número decimal).
- Un código postal leído como número ha perdido sus ceros iniciales o ha ganado un `.0`.

```python
usuarios = pd.read_csv("datos/bruto/usuarios.csv", dtype={"cp": "string"})
viajes["inicio_dt"] = pd.to_datetime(viajes["inicio"], format="%Y-%m-%d %H:%M:%S", errors="coerce")
print(viajes.loc[viajes["inicio_dt"].isna(), "inicio"].head())   # las que no encajan en el formato
```

{{< practicas "1.3" >}}

## 4. Estadística descriptiva imprescindible

Para resumir una variable numérica se usan medidas de **centro**, **dispersión** y **forma**:

| Medida | Qué dice | En pandas |
|---|---|---|
| Media | el valor «promedio»; muy sensible a valores extremos | `s.mean()` |
| Mediana | el valor central: la mitad está por debajo; robusta a extremos | `s.median()` |
| Moda | el valor más frecuente (útil también en categóricas) | `s.mode()` |
| Desviación típica | cuánto se alejan los valores de la media, en sus unidades | `s.std()` |
| Percentiles y cuartiles | el valor por debajo del cual queda un porcentaje (Q1 = 25 %, Q3 = 75 %) | `s.quantile([.25, .5, .75])` |
| Rango intercuartílico | Q3 − Q1: la anchura del 50 % central | `s.quantile(.75) - s.quantile(.25)` |
| **{{< g "asimetria" "Asimetría" >}}** | si la cola larga está a la derecha (positiva) o a la izquierda | `s.skew()` |

`df.describe()` da casi todas de golpe. Cuando la media y la mediana se separan mucho, la {{< g "distribucion" "distribución" >}} es asimétrica o hay valores extremos: en los minutos de los viajes, unos pocos viajes de horas (o errores de miles de minutos) arrastran la media hacia arriba, mientras la mediana apenas se mueve.

Para las categóricas, la herramienta es la **tabla de frecuencias**: `s.value_counts(dropna=False)` (con `dropna=False` para que aparezcan también los vacíos) y `normalize=True` para verla en proporciones.

{{< ilustra id="ud01-caja" alt="Diagrama de caja de los minutos de viaje. La caja va del 25 al 75 por ciento de los datos, la raya es la mediana, los bigotes llegan hasta los últimos valores normales y los puntos sueltos son atípicos." pie="La mitad de los viajes está dentro de la caja." >}}

{{< practicas "1.4" >}}

## 5. Explorar variable a variable

El **AED univariante** mira cada variable por separado, con una estadística y un gráfico:

| Tipo de variable | Gráfico | Qué buscar |
|---|---|---|
| Numérica | **histograma** (`sns.histplot`) | forma, varios picos, valores imposibles, colas |
| Numérica | **diagrama de caja** (`sns.boxplot`) | mediana, dispersión y puntos atípicos |
| Categórica | **barras** (`sns.countplot`) | categorías raras, repetidas con otra grafía, vacías |
| Fecha | recuento por día, hora o mes (`s.dt.hour.value_counts()`) | huecos, picos, fechas fuera de rango |

```python
import matplotlib.pyplot as plt
import seaborn as sns

fig, ax = plt.subplots(1, 2, figsize=(11, 4))
sns.histplot(viajes["minutos"].clip(upper=120), bins=60, ax=ax[0])     # recortado para ver la forma
sns.boxplot(x=viajes["minutos"], ax=ax[1])                              # sin recortar: aparecen los extremos
plt.tight_layout()
```

Un informe automático da una primera visión de todas las columnas en segundos: es el **{{< g "perfilado" "perfilado" >}}** de datos. La biblioteca **skrub** lo genera con una línea, con estadísticas, distribuciones y asociaciones entre columnas:

```python
from skrub import TableReport
TableReport(usuarios)                 # en Jupyter se muestra directamente
TableReport(viajes).write_html("informes/perfil-viajes.html")
```

El informe automático **no sustituye** al análisis: te dice que hay 30 géneros distintos, pero no si «H» y «HOMBRE» son lo mismo ni qué hacer con ellos.

{{< animacion titulo="Cómo se lee un diagrama de caja" alto="270" >}}
nodos:
  - {id: eje, x: 340, y: 200, t: "minutos del viaje →", forma: texto, w: 560, h: 20}
  - {id: caja, x: 250, y: 120, t: "", forma: caja, w: 140, h: 60, c: 1}
  - {id: med, x: 235, y: 75, t: "mediana", forma: texto, w: 90, h: 20}
  - {id: q1, x: 180, y: 165, t: "Q1", forma: texto, w: 40, h: 20}
  - {id: q3, x: 320, y: 165, t: "Q3", forma: texto, w: 40, h: 20}
  - {id: lm, x: 235, y: 120, t: "", forma: caja, w: 4, h: 60, c: 3}
  - {id: wl, x: 140, y: 120, t: "", forma: caja, w: 80, h: 3, c: 1}
  - {id: wr, x: 370, y: 120, t: "", forma: caja, w: 100, h: 3, c: 1}
  - {id: bi, x: 140, y: 100, t: "bigote", forma: texto, w: 70, h: 20}
  - {id: bd, x: 370, y: 100, t: "bigote", forma: texto, w: 70, h: 20}
  - {id: at, x: 590, y: 120, t: "● atípico", forma: texto, w: 100, h: 20}
  - {id: m, x: 340, y: 245, t: "", forma: texto, w: 600, h: 20}
flechas: []
pasos:
  - texto: "Ordenamos los minutos de todos los viajes de menor a mayor sobre un eje."
    mostrar: [eje, m]
    cambiar: {m: "Datos ordenados"}
  - texto: "La **caja** va del primer cuartil (**Q1**, el 25 % de los viajes dura menos) al tercero (**Q3**, el 75 %). Dentro está la mitad central de los viajes. Su anchura es el **rango intercuartílico** (IQR)."
    mostrar: [caja, q1, q3]
    cambiar: {m: "IQR = Q3 − Q1"}
  - texto: "La línea de dentro es la **mediana**. Si no está centrada en la caja, la distribución es asimétrica."
    mostrar: [med, lm]
    resaltar: [caja]
    cambiar: {m: "Mediana: la mitad por debajo, la mitad por encima"}
  - texto: "Los **bigotes** llegan hasta el último dato que no se aleja más de 1,5 · IQR de la caja."
    mostrar: [bi, bd, wl, wr]
    cambiar: {m: "Bigotes: hasta 1,5 · IQR"}
  - texto: "Lo que queda más allá se dibuja como punto: es un **atípico** según la regla de Tukey. Puede ser un error (un viaje de 4 000 minutos) o un caso raro pero real. El gráfico avisa; decidir es trabajo tuyo."
    mostrar: [at]
    cambiar: {m: "Más allá de los bigotes: posibles atípicos"}
{{< /animacion >}}

> [!TIP]
> **Mira veinte filas al azar.** `df.sample(20)` enseña problemas que ningún resumen muestra: textos cortados, unidades mezcladas o fechas imposibles.

{{< practicas "1.5" >}}

## 6. Explorar relaciones entre variables

El **AED bivariante** busca relaciones, que son lo que un modelo va a aprovechar:

| Variables | Herramienta | Ejemplo |
|---|---|---|
| Numérica y numérica | diagrama de dispersión y **{{< g "correlacion" "correlación" >}}** | minutos frente a km |
| Numérica y categórica | cajas por grupo, `groupby().agg()` | minutos por tipo de abono |
| Categórica y categórica | tabla cruzada (`pd.crosstab`) y mapa de calor | canal del aviso por categoría |
| Variable y tiempo | serie temporal, recuentos por hora y día | viajes por hora y día de la semana |

```python
print(viajes[["minutos", "km"]].corr(method="spearman"))
sns.scatterplot(data=viajes.sample(3000, random_state=1), x="km", y="minutos", alpha=.3)

viajes["hora"] = viajes["inicio_dt"].dt.hour
viajes["dia"] = viajes["inicio_dt"].dt.day_name()
sns.heatmap(pd.crosstab(viajes["dia"], viajes["hora"]), cmap="Blues")
```

La correlación de **Pearson** mide relaciones lineales y es sensible a atípicos; la de **Spearman** usa rangos y detecta cualquier relación creciente o decreciente. En los dos casos, **correlación no implica causalidad**: en BiciTuria hay menos viajes los días de lluvia **y** en enero, pero eso no significa que enero cause la lluvia.

Unir tablas amplía la exploración: viajes con el tiempo de su hora, con el barrio de su estación, con el abono de la persona. Cada unión es una oportunidad de descubrir claves que no casan.

{{< ilustra id="ud01-correlacion" alt="Tres nubes de puntos. Correlación cercana a más 1: suben juntas. Cercana a 0: sin forma. Cercana a menos 1: cuando una sube la otra baja." pie="El signo dice la dirección; el tamaño, lo juntos que están los puntos." >}}

{{< practicas "1.6" >}}

## 7. Detectar lo que está mal

El objetivo final del AED en este módulo es **localizar los problemas** antes de arreglarlos en la [UD03](/ud03-limpieza/). Hay cuatro familias:

| Problema | Ejemplos en BiciTuria | Cómo se detecta |
|---|---|---|
| **Datos incorrectos** | minutos negativos, años de nacimiento 1900 o 2031, estaciones 0 o 999 | reglas del dominio: rangos, listas de valores, integridad con otras tablas |
| **{{< g "ausente" "Valores ausentes" >}}** | km vacíos, destinos vacíos, lecturas de sensor sin bicis | `df.isna().sum()`, y también vacíos disfrazados: `""`, `"N/D"`, `0`, `-1` |
| **Mala codificación** | géneros «H», «HOMBRE», «Hombre»; códigos postales `46010.0`; textos con «Ã©» | `value_counts()`, tipos inesperados, patrones con expresiones regulares |
| **{{< g "atipico" "Valores atípicos" >}}** | viajes de varios días, picos de ocupación | cajas, regla del {{< g "iqr" "IQR" >}}, puntuación z, gráficos |
| **Duplicados** | el mismo viaje dos veces con distinto `id` | `df.duplicated(subset=[...])` sin la columna de identificador |

{{< ilustra id="ud01-errores" alt="Una tabla pequeña con cuatro errores señalados: una fila repetida, una batería del 140 por ciento, una fecha imposible, 31 de febrero, y un hueco." pie="Cuatro errores típicos en cinco filas." >}}

```python
q1, q3 = viajes["minutos"].quantile([.25, .75])
iqr = q3 - q1
atipicos = viajes[(viajes["minutos"] < q1 - 1.5 * iqr) | (viajes["minutos"] > q3 + 1.5 * iqr)]

z = (viajes["minutos"] - viajes["minutos"].mean()) / viajes["minutos"].std()
print((z.abs() > 3).sum(), "viajes a más de 3 desviaciones de la media")

columnas = ["usuario", "bici", "origen", "destino", "inicio", "fin"]
print(viajes.duplicated(subset=columnas).sum(), "viajes repetidos")
```

Un atípico **no es necesariamente un error**: un viaje de 3 horas por el cauce del Turia un domingo es raro pero posible; uno de 4 000 minutos, no. La regla estadística propone candidatos y el conocimiento del dominio decide. Por eso en esta unidad solo **se detecta y se anota**; el tratamiento llega en la UD03.

{{< practicas "1.7" >}}

## 8. Documentar el conjunto de datos

Todo lo descubierto se recoge en dos documentos que acompañan siempre al conjunto:

- El **diccionario de datos**: una fila por variable con nombre, descripción, tipo, unidades, valores permitidos, porcentaje de ausentes y observaciones.
- La **{{< g "ficha_datos" "ficha del conjunto de datos" >}}** (*datasheet for datasets*, propuesta por Timnit Gebru y otras investigadoras en 2018): un documento que responde a preguntas sobre el **motivo** por el que se creó, la **composición** (entidades, volumetría, relaciones, datos personales), el **proceso de recogida**, el **preprocesado** aplicado, los **usos** recomendados y desaconsejados, la **distribución** (licencia) y el **mantenimiento**.

| Sección de la ficha | Preguntas de ejemplo |
|---|---|
| Motivo | ¿Para qué se creó? ¿Quién lo financia? |
| Composición | ¿Qué representa cada fila? ¿Cuántas hay? ¿Hay datos personales o sensibles? ¿Falta información? |
| Recogida | ¿Cómo y cuándo se obtuvieron los datos? ¿Hay sensores, formularios, sistemas automáticos? |
| Preprocesado | ¿Se ha limpiado o transformado algo? ¿Se conservan los datos brutos? |
| Usos | ¿Para qué se ha usado ya? ¿Para qué **no** debería usarse? |
| Distribución y mantenimiento | ¿Con qué licencia se comparte? ¿Quién lo actualiza y cómo se comunican los errores? |

El Reglamento europeo de IA exige que los conjuntos de entrenamiento de los sistemas de alto riesgo estén documentados en este sentido (artículo 10): origen, preparación, hipótesis, disponibilidad, posibles sesgos y lagunas. Lo verás en la [UD02](/ud02-calidad-estadistica/).

{{< practicas "1.8" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué tipo de variable es el código postal de una persona?"
  options: ["Numérica continua", "Numérica discreta", "Categórica nominal (un identificador de zona)", "Fecha"]
  answer: 2
  explain: "Está formado por cifras pero no tiene sentido sumarlo ni promediarlo: identifica una zona."
- q: "Pandas lee como float64 una columna que deberían ser números enteros. ¿Qué es lo más probable?"
  options: ["Que el fichero esté corrupto", "Que la columna tenga valores ausentes", "Que sea una fecha", "Que pandas tenga un error"]
  answer: 1
  explain: "NaN es un valor decimal; para enteros con ausentes existe el tipo Int64."
- q: "La media de minutos de los viajes es mucho mayor que la mediana. ¿Qué sugiere?"
  options: ["Que no hay atípicos", "Una distribución asimétrica a la derecha o valores extremos que arrastran la media", "Que la mayoría de viajes son largos", "Que faltan datos"]
  answer: 1
  explain: "La mediana es robusta a extremos; la media no."
- q: "¿Qué gráfico es más adecuado para ver la relación entre el día de la semana y la hora de los viajes?"
  options: ["Un histograma de minutos", "Un mapa de calor de una tabla cruzada día × hora", "Un diagrama de sectores", "Un diagrama de caja de km"]
  answer: 1
  explain: "Dos variables categóricas (o discretas) se resumen con una tabla cruzada."
- q: "Según la regla de Tukey, un valor es atípico si…"
  options: ["Está por encima de la media", "Está más allá de 1,5 veces el IQR por debajo de Q1 o por encima de Q3", "Es negativo", "Aparece solo una vez"]
  answer: 1
  explain: "Es la regla que usan los bigotes del diagrama de caja."
- q: "¿Por qué no se busca duplicados en los viajes con df.duplicated() sin más?"
  options: ["Porque es lento", "Porque la columna id es distinta en cada fila, también en los viajes repetidos", "Porque no hay duplicados", "Porque solo funciona con números"]
  answer: 1
  explain: "Hay que comparar las columnas que describen el viaje, sin el identificador."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud01-conjuntos-y-aed/ud01-juego/): quiz, parejas y caza de errores.
