---
title: "UD04 · Teoría"
weight: 1
bookToc: true
---

# UD04 · Variables sintéticas y particiones

## Resumen del tema

Un modelo no aprende de los datos tal como llegan, sino de **variables** pensadas para él. En esta última unidad construyes el conjunto de entrenamiento de BiciTuria: añades **variables sintéticas** (escaladas, codificadas, de calendario, retardos y medias móviles) según la técnica de inteligencia artificial que se vaya a usar, aprendes a evitar la **fuga de datos**, el error más traicionero de esta fase, y divides el conjunto en **particiones de entrenamiento, validación y test** de la forma que corresponde a cada problema.

{{< ra "RA3:c,d,e" >}}

> [!TIP]
> **Desde cero.** Para adivinar cuánta gente comerá mañana en el comedor del instituto, no te sirve una lista de cada bandeja servida. Te sirve saber qué día de la semana es, si hay excursión, cuánta gente vino el mismo día la semana pasada y la media de la última semana. Esas son **variables sintéticas**: no estaban en los datos, se calculan a partir de ellos. Y, por supuesto, no vale usar el número de bandejas de mañana para predecir mañana.

### Objetivos de aprendizaje

- Construir variables sintéticas según el diseño del modelo y la técnica de IA prevista.
- Estandarizar atributos a media cero y desviación típica uno.
- Reescalar atributos a un rango predefinido.
- Codificar variables categóricas.
- Crear variables de calendario, retardos y medias móviles con ventanas deslizantes temporales.
- Reconocer y evitar la fuga de datos.
- Dividir el conjunto en particiones de entrenamiento, validación y test.

---

## 1. Variables sintéticas: qué son y cuáles necesita cada técnica

Una **{{< g "sintetica" "variable sintética" >}}** es una variable que no está en los datos originales y se calcula a partir de ellos para que el modelo aprenda mejor. Crearlas (la *ingeniería de variables*) es muchas veces lo que más mejora un modelo, más que cambiar de algoritmo.

Qué variables hacen falta **depende de la técnica de IA** en la que se base el modelo:

| Técnica | Qué necesita | Variables sintéticas típicas |
|---|---|---|
| Regresión lineal y logística | relaciones lineales, escalas comparables (con regularización) | estandarización, logaritmos, interacciones, one-hot |
| Vecinos más próximos, K-medias, SVM | distancias: **todas** las variables en la misma escala | estandarización o reescalado; codificación numérica |
| Árboles, bosques aleatorios, *gradient boosting* | no necesitan escalar; aprovechan bien ratios y retardos | proporciones, diferencias, variables de calendario, retardos |
| Redes neuronales | entradas pequeñas y centradas | reescalado o estandarización; *embeddings* para categorías |
| Series temporales | memoria del pasado | retardos, medias móviles, calendario |

En BiciTuria construirás dos conjuntos, uno por cada diseño de la [UD03](/ud03-limpieza/):

- **Por estación y hora** (regresión y clasificación con árboles): viajes que salen en esa hora, calendario, tiempo, retardos y medias móviles.
- **Por persona** (agrupamiento con K-medias): número de viajes, duración media, proporción de viajes en hora punta y en fin de semana, estaciones distintas usadas, todo **estandarizado**.

{{< practicas "4.1" >}}

## 2. Estandarización: media cero y desviación típica uno

La **{{< g "estandarizacion" "estandarización" >}}** (también llamada normalización *z*) resta la media y divide por la desviación típica:

**z = (x − media) / desviación típica**

{{< ilustra id="ud04-escalas" alt="La distancia va de 0 a 9000 metros y las personas de 1 a 4. Sin escalar, la distancia lo tapa todo. Estandarizadas, las dos tienen media cero y se comparan en igualdad." pie="Sin escalar manda la columna con los números más grandes." >}}

El resultado tiene media 0 y desviación típica 1, y se lee como «cuántas desviaciones se aleja este valor de la media». No cambia la forma de la distribución: si era asimétrica, lo sigue siendo.

```python
from sklearn.preprocessing import StandardScaler

esc = StandardScaler()
X_tr = esc.fit_transform(personas_tr[["viajes", "minutos_medios", "prop_punta"]])
X_te = esc.transform(personas_te[["viajes", "minutos_medios", "prop_punta"]])
print(X_tr.mean(axis=0).round(3), X_tr.std(axis=0).round(3))   # [0 0 0] [1 1 1]
```

La media y la desviación se aprenden del **entrenamiento** (`fit`) y se aplican tal cual a validación y test (`transform`). Si hay atípicos fuertes, `RobustScaler` usa la mediana y el rango intercuartílico en lugar de la media y la desviación.

{{< practicas "4.2" >}}

## 3. Reescalado a un rango predefinido

El **{{< g "reescalado" "reescalado" >}}** (*min-max*) lleva los valores a un rango fijo, normalmente [0, 1]:

**x' = (x − mínimo) / (máximo − mínimo)**

Es útil cuando el algoritmo espera entradas acotadas (redes neuronales, imágenes con píxeles de 0 a 255) o cuando la variable tiene límites naturales (bicis libres de 0 a la capacidad). Su punto débil son los atípicos: un solo valor enorme aplasta a todos los demás cerca del 0.

| | Estandarización | Reescalado min-max |
|---|---|---|
| Resultado | media 0, desviación 1, sin límites | dentro de [0, 1] (o el rango elegido) |
| Sensible a atípicos | algo (usar `RobustScaler` si hay muchos) | mucho |
| Cuándo | distancias, modelos lineales, K-medias | redes neuronales, variables acotadas |
| En scikit-learn | `StandardScaler` | `MinMaxScaler(feature_range=(0, 1))` |

Un valor del test puede quedar fuera de [0, 1] si es mayor que el máximo del entrenamiento; es normal y no es un error (con `clip=True` se recorta).

{{< practicas "4.3" >}}

## 4. Transformaciones y combinaciones

Otras variables sintéticas frecuentes:

- **Transformaciones** de una variable: `log1p` para distribuciones con cola larga (minutos, viajes por persona), raíz cuadrada, potencias.
- **Proporciones**: bicis libres / capacidad (la ocupación en %), viajes en hora punta / viajes totales.
- **Diferencias**: minutos reales − minutos incluidos en la tarifa (30), temperatura − media del mes.
- **Interacciones**: lluvia × fin de semana, si el efecto de la lluvia cambia los fines de semana.
- **Agregados por entidad**: para cada persona, número de viajes, duración media, estaciones distintas, días activos.
- **Indicadores**: `km_faltaba`, `es_festivo`, `estacion_nueva` (abierta hace menos de 3 meses).

```python
personas = (viajes.groupby("usuario")
            .agg(viajes=("id", "size"),
                 minutos_medios=("minutos", "median"),
                 prop_punta=("hora", lambda h: h.isin([7, 8, 9, 17, 18, 19]).mean()),
                 prop_finde=("dia_semana", lambda d: (d >= 5).mean()),
                 estaciones=("origen", "nunique")))
personas["log_viajes"] = np.log1p(personas["viajes"])
```

{{< ilustra id="ud01-log" alt="A la izquierda, un histograma con casi todos los valores pequeños y una cola larga. A la derecha, los mismos datos tras el logaritmo: la forma queda simétrica." pie="El logaritmo encoge la cola y reparte los valores." >}}

{{< practicas "4.4" >}}

## 5. Codificar las variables categóricas

Casi todos los algoritmos trabajan con números, así que las categorías hay que **codificarlas**:

| Codificación | Cómo | Cuándo | Cuidado |
|---|---|---|---|
| **{{< g "one_hot" "One-hot" >}}** | una columna 0/1 por categoría | nominales con pocas categorías | muchas columnas si la cardinalidad es alta |
| **Ordinal** | un entero por categoría, respetando el orden | ordinales (abono ocasional < mensual < anual) | en nominales inventa un orden que no existe |
| **Frecuencia** | la proporción de casos de la categoría | cardinalidad alta | dos categorías con la misma frecuencia se confunden |
| **Por objetivo** (*target encoding*) | la media de la etiqueta en esa categoría | cardinalidad alta y relación fuerte con la etiqueta | **fuga** si no se calcula con validación cruzada (`TargetEncoder` de scikit-learn lo hace) |
| **Por similitud** | parecido entre las cadenas | categorías sucias o con muchas grafías | `GapEncoder` y `MinHashEncoder` de skrub |

```python
from sklearn.preprocessing import OneHotEncoder, OrdinalEncoder

ohe = OneHotEncoder(handle_unknown="ignore", sparse_output=False)
barrios = ohe.fit_transform(tr[["barrio"]])

orden = OrdinalEncoder(categories=[["ocasional", "mensual", "anual"]])
abono = orden.fit_transform(tr[["abono"]])
```

`handle_unknown="ignore"` evita que el modelo falle si en el futuro aparece una categoría nueva (una estación que se abre después del entrenamiento).

{{< ilustra id="ud01-onehot" alt="La columna tiempo con sol, lluvia y nubes se convierte en tres columnas de ceros y unos. Con 1, 2 y 3 el modelo creería que nubes es el triple que sol." pie="Una columna por valor: así no se inventa un orden que no existe." >}}

{{< practicas "4.5" >}}

## 6. Calendario, ciclos y retardos

En problemas que dependen del tiempo, como la demanda de bicis, las variables más potentes salen del **calendario** y del **pasado**:

- **Calendario**: hora, día de la semana, mes, fin de semana, festivo, vacaciones escolares, días especiales (Fallas). Se obtienen con el accesor `.dt` de pandas y una lista de festivos.
- **Codificación cíclica**: la hora 23 está al lado de la 0, pero como número están lejos. Se representa con dos variables, seno y coseno, que colocan las horas en un círculo:

  ```python
  h["hora_sen"] = np.sin(2 * np.pi * h["hora"].dt.hour / 24)
  h["hora_cos"] = np.cos(2 * np.pi * h["hora"].dt.hour / 24)
  ```

- **{{< g "retardo" "Retardos" >}}** (*lags*): el valor de la variable en momentos anteriores. Para predecir los viajes de una estación a las 8:00, los viajes de esa estación ayer a las 8:00 (retardo 24) y hace una semana a las 8:00 (retardo 168) son muy informativos. Se calculan **por estación** con `groupby().shift()`.

Primero hay que tener **todas** las horas, también las que no tuvieron viajes (con 0); si no, `shift(24)` no sería «24 horas antes» sino «24 filas antes».

{{< ilustra id="ud04-ciclo" alt="La hora colocada en un reloj de 24 horas. Las 23 y las 0 son vecinas en el círculo, aunque como números estén a 23 de distancia. Por eso se usan el seno y el coseno." pie="En el círculo, las 23 y las 0 están juntas." >}}

{{< practicas "4.6" >}}

## 7. Medias móviles con ventanas deslizantes

Una **{{< g "media_movil" "media móvil" >}}** es la media de los valores dentro de una **{{< g "ventana" "ventana deslizante" >}}** temporal que avanza paso a paso. Suaviza el ruido y resume la tendencia reciente: «la media de viajes de las últimas 24 horas» o «la media de los últimos 7 días a esta misma hora».

```python
h = h.sort_values(["origen", "hora"])
g = h.groupby("origen")["viajes"]

h["lag_24"] = g.shift(24)
h["media_24h"] = g.transform(lambda s: s.shift(1).rolling(24, min_periods=12).mean())
h["media_7d_misma_hora"] = (h.groupby(["origen", h["hora"].dt.hour])["viajes"]
                             .transform(lambda s: s.shift(1).rolling(7, min_periods=3).mean()))
```

Tres detalles que marcan la diferencia:

- El `shift(1)` **antes** del `rolling`: la ventana debe acabar en la hora **anterior**. Sin él, la media incluye el propio valor que queremos predecir y hay fuga.
- `min_periods` dice cuántos valores hacen falta como mínimo; las primeras horas de cada estación quedan vacías.
- Las ventanas se calculan **por estación** (`groupby`), para no mezclar los datos de una estación con los de la anterior.

Además de la media se pueden calcular otras estadísticas móviles (suma, máximo, desviación) y **ventanas exponenciales** (`ewm`), que dan más peso a lo más reciente.

{{< animacion titulo="Una media móvil de 3 horas sin mirar al futuro" alto="280" >}}
nodos:
  - {id: v1, x: 80, y: 80, t: "7:00", sub: "4 viajes", forma: caja, w: 90, h: 50, c: 1}
  - {id: v2, x: 180, y: 80, t: "8:00", sub: "9 viajes", forma: caja, w: 90, h: 50, c: 1}
  - {id: v3, x: 280, y: 80, t: "9:00", sub: "11 viajes", forma: caja, w: 90, h: 50, c: 1}
  - {id: v4, x: 380, y: 80, t: "10:00", sub: "6 viajes", forma: caja, w: 90, h: 50, c: 1}
  - {id: v5, x: 480, y: 80, t: "11:00", sub: "? viajes", forma: caja, w: 90, h: 50, c: 3}
  - {id: r4, x: 380, y: 180, t: "media_3h", sub: "8,0", forma: caja, w: 90, h: 50, c: 2}
  - {id: r5, x: 480, y: 180, t: "media_3h", sub: "8,7", forma: caja, w: 90, h: 50, c: 2}
  - {id: m, x: 320, y: 255, t: "", forma: texto, w: 600, h: 20}
flechas: []
pasos:
  - texto: "Tenemos los viajes por hora de una estación. Queremos una variable que resuma las **3 horas anteriores** a cada hora."
    mostrar: [v1, v2, v3, v4, m]
    cambiar: {m: "Serie de viajes por hora"}
  - texto: "Para las 10:00, la ventana abarca **7:00, 8:00 y 9:00**: (4 + 9 + 11) / 3 = **8,0**. El valor de las 10:00 no entra, porque es el que el modelo tendrá que predecir."
    resaltar: [v1, v2, v3]
    mostrar: [r4]
    cambiar: {m: "shift(1) y rolling(3)"}
  - texto: "La ventana **se desliza** una hora: para las 11:00 abarca 8:00, 9:00 y 10:00: (9 + 11 + 6) / 3 = **8,7**."
    resaltar: [v2, v3, v4]
    mostrar: [v5, r5]
    cambiar: {m: "La ventana avanza paso a paso"}
  - texto: "Así, a las 11:00 el modelo dispone de la media reciente sin conocer todavía los viajes de las 11:00. Si la ventana incluyera la hora actual, el modelo «haría trampa» con un dato que en la realidad aún no existe: eso es una **fuga de datos**."
    resaltar: [v5]
    cambiar: {m: "Nunca dentro de la ventana el valor que se predice"}
{{< /animacion >}}

{{< practicas "4.7" >}}

## 8. La fuga de datos

Hay **{{< g "fuga" "fuga de datos" >}}** cuando el modelo, al entrenar, usa información que **no tendría disponible** en el momento de predecir. El resultado es un modelo que parece excelente en las pruebas y fracasa en la realidad. Es uno de los errores más frecuentes, también en artículos científicos. Las formas típicas:

| Fuga | Ejemplo en BiciTuria | Cómo se evita |
|---|---|---|
| Variable del futuro | usar el destino o los minutos del viaje para predecir cuántos viajes salen | preguntar de cada variable: ¿la sabré en el momento de predecir? |
| Ventana que incluye el presente | media móvil sin `shift(1)` | desplazar antes de calcular |
| Preparar con todos los datos | estandarizar o imputar con la media de todo el conjunto antes de dividir | ajustar (`fit`) solo con el entrenamiento; usar canalizaciones |
| Partición aleatoria en datos temporales | entrenar con julio y probar con junio | particiones temporales |
| Mismo individuo en dos particiones | viajes de una misma persona en entrenamiento y test, cuando se quiere predecir para personas nuevas | particiones por grupo |
| Duplicados repartidos | el mismo viaje duplicado en entrenamiento y en test | eliminar duplicados antes de dividir |

{{< ilustra id="ud04-fuga" alt="Fuga de datos: para predecir las bicis de las 9 se usa una columna que solo se conoce a las 12. En las pruebas el modelo acierta casi todo; en la realidad ese dato aún no existe." pie="Pregunta siempre: ¿este dato existía en el momento de predecir?" >}}

Una señal de alarma: si un modelo da resultados **demasiado buenos** para lo difícil que es el problema, lo primero es buscar una fuga.

> [!TIP]
> **La pregunta contra las fugas:** «en el momento de predecir, ¿ya sabré este dato?». Hazla con cada columna.

{{< practicas "4.8" >}}

## 9. Particiones de entrenamiento, validación y test

El conjunto depurado se divide en **{{< g "particion" "particiones" >}}** con funciones distintas:

| Partición | Para qué | Tamaño orientativo |
|---|---|---|
| **Entrenamiento** | ajustar el modelo y los pasos de preparación | 60-80 % |
| **Validación** | comparar modelos, elegir hiperparámetros y variables | 10-20 % |
| **Test** | estimar al final, **una sola vez**, cómo funcionará con datos nuevos | 10-20 % |

El test no se mira hasta el final: si se usa para tomar decisiones, deja de ser una estimación honesta. La forma de dividir depende del problema:

- **Aleatoria**, cuando los ejemplos son independientes entre sí: `train_test_split(X, y, test_size=0.2, random_state=2026)`.
- **{{< g "estratificar" "Estratificada" >}}**, cuando hay clases desequilibradas: `stratify=y` mantiene la proporción de horas con la estación vacía en cada partición.
- **Temporal**, cuando los datos tienen orden en el tiempo (la demanda): entrenamiento con enero-agosto, validación con septiembre-octubre, test con noviembre-diciembre. Se predice el futuro con el pasado, como en la realidad.
- **Por grupos**, cuando se quiere generalizar a individuos nuevos: `GroupShuffleSplit` deja a cada persona o estación entera en una sola partición.

La **{{< g "validacion_cruzada" "validación cruzada" >}}** aprovecha mejor los datos cuando son pocos: divide el entrenamiento en *k* partes, entrena *k* veces dejando cada vez una fuera para validar y promedia. Tiene sus variantes estratificada (`StratifiedKFold`), por grupos (`GroupKFold`) y temporal (`TimeSeriesSplit`, en la que la parte de validación siempre va después de la de entrenamiento).

```python
from sklearn.model_selection import train_test_split, TimeSeriesSplit

# demanda por estación y hora: partición temporal
tr = h[h["hora"] < "2026-09-01"]
va = h[(h["hora"] >= "2026-09-01") & (h["hora"] < "2026-11-01")]
te = h[h["hora"] >= "2026-11-01"]

# ¿se vaciará?: clase desequilibrada, partición estratificada
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.2, stratify=y, random_state=2026)
```

{{< ilustra id="ud03-cortar" alt="Para dividir una serie se corta por una fecha: antes para entrenar y después para probar. Si se reparten los días al azar, el modelo entrena con días del futuro y el resultado engaña." pie="El futuro nunca puede estar en el entrenamiento." >}}

{{< practicas "4.9" >}}

## 10. El conjunto final

El resultado de este módulo es un conjunto listo para entrenar, que se entrega con:

- Las **particiones** en ficheros separados (`datos/modelo/demanda_entrenamiento.parquet`, `…_validacion`, `…_test`), generadas por código con una semilla fija.
- La **canalización** de preparación (imputación, escalado, codificación) **sin ajustar**, para que quien entrene la ajuste con el entrenamiento: una canalización de scikit-learn se puede guardar en un fichero y reutilizar.
- La **descripción de cada variable sintética**: cómo se calcula, con qué ventana, qué técnica la necesita y por qué no tiene fuga.
- La **ficha del conjunto de datos** actualizada con el preprocesado aplicado y las particiones.

Con todo ello, en [Diseño y evaluación de modelos](https://lorenalresusta.github.io/Modelos-AA/) se podrán entrenar y comparar modelos de forma honesta.

{{< practicas "4.10" >}}

## Autoevaluación

{{< quiz >}}
- q: "Vas a agrupar personas con K-medias usando número de viajes (de 1 a 900) y proporción de viajes en hora punta (de 0 a 1). ¿Qué hay que hacer antes?"
  options: ["Nada", "Estandarizar o reescalar las dos variables", "Codificarlas con one-hot", "Calcular su media móvil"]
  answer: 1
  explain: "K-medias usa distancias: sin escalar, el número de viajes dominaría por completo."
- q: "Tras estandarizar una variable con StandardScaler, ¿qué media y desviación tiene en el entrenamiento?"
  options: ["Media 1 y desviación 0", "Media 0 y desviación 1", "Mínimo 0 y máximo 1", "Las mismas que antes"]
  answer: 1
  explain: "z = (x − media) / desviación."
- q: "¿Por qué la hora del día se codifica a veces con seno y coseno?"
  options: ["Para que ocupe menos", "Para que la hora 23 quede cerca de la 0, como en un reloj", "Porque los modelos no admiten enteros", "Para reescalarla a [0, 1]"]
  answer: 1
  explain: "La codificación cíclica respeta que el tiempo da la vuelta."
- q: "Una media móvil de 24 horas calculada sin shift(1) para predecir los viajes de cada hora…"
  options: ["Es correcta", "Tiene fuga: incluye el valor que se quiere predecir", "Da error", "Es una variable categórica"]
  answer: 1
  explain: "La ventana debe terminar en la hora anterior."
- q: "Para predecir la demanda de la semana que viene, ¿qué partición es la adecuada?"
  options: ["Aleatoria", "Temporal: entrenar con el pasado y probar con lo más reciente", "Estratificada por barrio", "Ninguna: se usa todo para entrenar"]
  answer: 1
  explain: "En datos temporales, mezclar al azar deja que el modelo vea el futuro."
- q: "¿Para qué sirve el conjunto de test?"
  options: ["Para elegir hiperparámetros", "Para estimar una sola vez, al final, el rendimiento con datos nuevos", "Para entrenar más", "Para imputar ausentes"]
  answer: 1
  explain: "Si se usa para decidir, deja de ser una estimación honesta: para decidir está la validación."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud04-variables-y-particiones/ud04-juego/): quiz, parejas y caza de errores.
