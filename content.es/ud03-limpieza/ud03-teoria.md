---
title: "UD03 · Teoría"
weight: 1
bookToc: true
---

# UD03 · Selección, limpieza y depuración

## Resumen del tema

Con la exploración y el informe de calidad en la mano, toca **decidir y actuar**. En esta unidad seleccionas los atributos que se quedan según lo que necesita el diseño del modelo, y aplicas las técnicas de limpieza y depuración: arreglar tipos y formatos, eliminar duplicados, normalizar textos y categorías, tratar los valores ausentes y los atípicos, normalizar y categorizar variables. Todo con código reproducible que deja intactos los datos brutos y que se puede aplicar igual, mañana, a los datos nuevos.

{{< ra "RA3:a,b" >}}

> [!TIP]
> **Desde cero.** Limpiar datos no es «borrar lo que está mal». Es como restaurar un mueble: primero decides qué piezas conservas, después arreglas cada una con la técnica adecuada (lijar, encolar, sustituir) y apuntas lo que has hecho, para poder repetirlo con el siguiente mueble y para que nadie crea que la pata nueva es original.

### Objetivos de aprendizaje

- Identificar y seleccionar los atributos según el diseño y las verificaciones realizadas.
- Aplicar los principios de una limpieza reproducible.
- Corregir tipos y formatos, duplicados, textos y categorías.
- Distinguir los mecanismos de ausencia y elegir una técnica de imputación.
- Tratar los valores atípicos con criterio.
- Normalizar y categorizar variables.
- Encadenar la limpieza en una canalización que se ajusta con los datos de entrenamiento.

---

## 1. Seleccionar los atributos

No todos los atributos deben llegar al modelo. La selección parte de dos cosas: la **especificación del diseño** (qué se quiere predecir, con qué información se contará en el momento de predecir, qué está prohibido usar) y los **resultados de las verificaciones** de la UD02. Para cada {{< g "atributo" "atributo" >}} se decide si se queda, se transforma o se descarta:

| Tipo de atributo | Ejemplo en BiciTuria | Decisión habitual |
|---|---|---|
| Útil y disponible al predecir | hora, día de la semana, estación, temperatura | se queda |
| Identificador sin significado | `id` del viaje | se descarta (salvo para unir tablas) |
| Constante o casi constante | una columna que vale lo mismo en el 99,9 % de las filas | se descarta: no aporta información |
| Con demasiados ausentes | una columna con un 70 % vacío | se descarta o se sustituye por un indicador «falta» |
| Redundante | `minutos` y `fin − inicio` dicen lo mismo | se queda una de las dos |
| **Fuga**: no estará disponible al predecir | el destino del viaje, para predecir cuántos viajes saldrán | se descarta (ver la [UD04](/ud04-variables-y-particiones/)) |
| Sensible o protegida | género, edad | se decide de forma explícita y documentada: puede ser necesaria para medir sesgos aunque no se use para predecir |
| Texto libre | el texto del aviso | se transforma (en el módulo de Componentes) |

Hay técnicas automáticas que ayudan a encontrar candidatos (varianza baja con `VarianceThreshold`, correlación muy alta entre dos atributos, información mutua con la etiqueta), pero la decisión es de diseño y queda escrita con su motivo. Seleccionar es también **descartar filas**: si el modelo solo se usará para las estaciones activas, las estaciones dadas de baja sobran.

{{< practicas "3.1" >}}

## 2. Principios de una limpieza reproducible

Antes de tocar nada, cinco reglas que separan una limpieza profesional de un apaño:

1. **Los datos brutos no se modifican nunca.** Se leen de `datos/bruto/` y el resultado se escribe en `datos/limpio/`.
2. **Todo con código**, nada a mano en una hoja de cálculo. Si mañana llegan datos nuevos, se vuelve a ejecutar.
3. **Cada paso, una función** pequeña y probada, que recibe un *DataFrame* y devuelve otro. Se encadenan con `.pipe()`.
4. **Registrar lo que se hace**: cuántas filas se eliminan o cambian en cada paso y por qué. Un registro de limpieza permite auditar y explicar.
5. **Lo que se aprende de los datos se aprende solo del entrenamiento**: la media para imputar, los límites para recortar, las categorías conocidas. Lo verás con detalle en la UD04; por eso la última sección de esta unidad usa canalizaciones de scikit-learn.

```python
import logging
log = logging.getLogger("limpieza")

def paso(nombre):
    def deco(f):
        def envoltura(df, *a, **k):
            antes = len(df)
            r = f(df, *a, **k)
            log.info("%s: %d → %d filas", nombre, antes, len(r))
            return r
        return envoltura
    return deco

limpio = (viajes_brutos
          .pipe(arreglar_tipos)
          .pipe(quitar_duplicados)
          .pipe(filtrar_imposibles))
```

{{< practicas "3.2" >}}

## 3. Tipos y formatos

Lo primero es que cada columna tenga el **tipo que le corresponde**, porque muchos problemas se detectan solos al convertir:

- **Fechas en varios formatos**: se convierte con el formato principal y, a lo que falle, se le aplica el segundo. Nunca se deja que pandas «adivine» fechas como `03/04/2026`, que puede ser 3 de abril o 4 de marzo.

  ```python
  iso = pd.to_datetime(v["inicio"], format="%Y-%m-%d %H:%M:%S", errors="coerce")
  esp = pd.to_datetime(v["inicio"], format="%d/%m/%Y %H:%M", errors="coerce")
  v["inicio"] = iso.fillna(esp)          # lo que siga vacío no encaja en ningún formato
  ```

- **Números como texto**: comas decimales, espacios, símbolos de moneda. `pd.to_numeric(s.str.replace(",", "."), errors="coerce")` y después se revisa lo que quedó vacío.
- **Identificadores y códigos** como texto, con su formato normalizado. Los códigos postales de BiciTuria aparecen como `46010.0`, `" 46010"` o `6010`; se limpian con expresiones regulares y se validan contra la lista de códigos conocidos.
- **Categorías** con el tipo `category` (y orden, si lo tienen): ocupan menos y evitan valores inesperados.
- **Enteros con ausentes** con el tipo `Int64` de pandas, que admite `<NA>` sin convertirse en decimal.

{{< practicas "3.3" >}}

## 4. Duplicados

Un {{< g "duplicado" "duplicado" >}} infla los recuentos y, si acaba repartido entre entrenamiento y test, hace que el modelo parezca mejor de lo que es (se examina con preguntas que ya ha visto).

- **Exactos**: todas las columnas iguales salvo el identificador. `df.drop_duplicates(subset=columnas_que_describen_el_registro)`.
- **Aproximados**: el mismo registro con pequeñas diferencias («Calle de las Flores» y «C/ de las Flores»; la misma lectura con un segundo de diferencia). Se normaliza primero (textos, redondeo de horas) y se buscan duplicados después, o se comparan cadenas por similitud.
- **Por clave**: dos filas con la misma clave y datos distintos (dos lecturas de la misma estación y hora con valores diferentes). No basta con borrar una: hay que decidir cuál vale (la última, la media) y registrarlo.

Antes de borrar, se **cuenta** y se **mira**: a veces lo que parece un duplicado son dos sucesos reales (dos personas que sacan bici a la vez en la misma estación con abonos distintos no son un duplicado).

{{< practicas "3.4" >}}

## 5. Textos y categorías

La **{{< g "normalizacion" "normalización" >}}** de textos pone todas las grafías de un mismo valor en una forma común:

```python
import unicodedata

def normalizar(s: pd.Series) -> pd.Series:
    s = s.astype("string").str.strip().str.lower()
    return s.map(lambda t: unicodedata.normalize("NFC", t) if isinstance(t, str) else t)

MAPA_GENERO = {"h": "hombre", "hombre": "hombre", "m": None, "mujer": "mujer",
               "no binario": "no binario", "prefiero no decirlo": "prefiero no decirlo", "": None}
usuarios["genero"] = normalizar(usuarios["genero"]).map(MAPA_GENERO)
```

Fíjate en la «m»: ¿es «mujer» o «masculino»? Cuando un valor es **ambiguo**, no se adivina: se marca como ausente y se documenta la decisión.

Otros arreglos habituales de texto:

- **Codificación rota** («estaciÃ³n»): el texto se guardó en UTF-8 y se leyó como Latin-1. Se revierte con `t.encode("latin-1").decode("utf-8")` cuando el patrón aparece, comprobando que no falla (la biblioteca `ftfy` lo hace de forma más general).
- **Mayúsculas sostenidas**, espacios dobles, signos repetidos («!!!»): se normalizan si no aportan información, o se convierten en un atributo («escrito en mayúsculas») si pueden aportarla.
- **{{< g "regex" "Expresiones regulares" >}}** para validar y extraer: `s.str.extract(r"(\d{5})")` saca un código postal de un texto; `s.str.fullmatch(r"B\d{4}")` comprueba el formato de una bici.
- **Categorías raras**: se agrupan en «otras» cuando tienen muy pocos casos, siguiendo la recomendación del informe de calidad.

{{< practicas "3.5" >}}

## 6. Valores ausentes

Antes de rellenar un {{< g "ausente" "valor ausente" >}} hay que preguntarse **por qué falta**, porque el mecanismo decide la técnica:

| Mecanismo | Significado | Ejemplo | Consecuencia |
|---|---|---|---|
| **MCAR** (completamente al azar) | la ausencia no depende de nada | un fallo de red aleatorio deja km vacíos | eliminar o imputar no introduce sesgo, solo reduce datos |
| **MAR** (al azar condicionado) | depende de otras variables observadas | el sensor de una estación concreta falla más | se puede imputar usando esas otras variables |
| **MNAR** (no al azar) | depende del propio valor ausente | la gente mayor deja más en blanco el año de nacimiento | cualquier técnica sesga; hay que documentarlo y, si se puede, recoger mejor el dato |

Las técnicas, de más simple a más elaborada:

| Técnica | Cuándo | Cuidado |
|---|---|---|
| Eliminar filas | pocos ausentes y MCAR | se pierden datos y se puede sesgar si no es MCAR |
| Eliminar la columna | muchos ausentes y poco valor | se pierde la variable |
| Constante o categoría «desconocido» | categóricas | crea una categoría que el modelo puede aprender |
| Media o mediana (numéricas), moda (categóricas) | pocos ausentes; la mediana si hay atípicos | reduce la variabilidad y debilita relaciones |
| Por grupo | MAR: mediana de km de los viajes entre las mismas estaciones | mejor que la media global |
| Interpolación temporal | series: lecturas de sensor que faltan entre dos conocidas | solo con huecos cortos |
| Vecinos más parecidos (`KNNImputer`) o un modelo (`IterativeImputer`) | relaciones fuertes entre variables | más lento; también se ajusta solo con el entrenamiento |
| Añadir un **indicador** «faltaba» | siempre que la ausencia pueda ser informativa | una columna más |

```python
from sklearn.impute import SimpleImputer

imp = SimpleImputer(strategy="median", add_indicator=True)
X_tr = imp.fit_transform(entrenamiento[["km", "minutos"]])   # aprende las medianas del entrenamiento
X_te = imp.transform(prueba[["km", "minutos"]])              # las aplica sin volver a calcularlas

# km que faltan: mediana de los viajes entre las mismas estaciones
v["km"] = v["km"].fillna(v.groupby(["origen", "destino"])["km"].transform("median"))
# lecturas de sensor: interpolar huecos de hasta 2 horas
ocup["bicis"] = ocup.groupby("estacion")["bicis"].transform(lambda s: s.interpolate(limit=2))
```

**Nunca** se convierte un ausente en 0 sin pensarlo: un 0 es un dato (la estación está vacía) y un ausente es la falta de dato (el sensor no respondió).

> [!WARNING]
> **Error típico:** `dropna()` nada más empezar. Mira antes cuántas filas pierdes y de quién son. Quizá borras a todas las personas mayores.

{{< ilustra id="ud03-ausentes" alt="Una columna con un hueco y tres salidas. Borrar la fila pierde los demás datos. Poner la mediana conserva la fila pero inventa un valor. Marcarlo añade una columna que dice que faltaba." pie="Rellenar inventa un dato: conviene marcar que faltaba." >}}

{{< practicas "3.6" >}}

## 7. Valores atípicos

En la UD01 los detectaste; ahora hay que **decidir** qué hacer con cada {{< g "atipico" "atípico" >}}:

| Situación | Ejemplo | Tratamiento |
|---|---|---|
| Error evidente con corrección conocida | minutos negativos que son el valor correcto con el signo cambiado (se comprueba con fin − inicio) | **corregir** |
| Error sin corrección posible | viaje de 4 000 minutos con fin incoherente | **marcar como ausente** y tratarlo como tal, o eliminar la fila |
| Valor real pero extremo que perjudica al modelo | viajes de 6 horas un domingo | **recortar** (*winsorizar*) a un percentil, por ejemplo el 99 |
| Distribución muy asimétrica | km, minutos | **transformar** con logaritmo (`np.log1p`) |
| Valor real e importante | un pico de demanda el día de una mascletà | **conservar**; puede ser justo lo que interesa predecir |

```python
dur = (v["fin"] - v["inicio"]).dt.total_seconds() / 60
signo = (v["minutos"] < 0) & ((v["minutos"].abs() - dur).abs() < 1)
v.loc[signo, "minutos"] = -v.loc[signo, "minutos"]             # corregir el signo

imposible = (v["minutos"] <= 0) | (v["minutos"] > 720)
v.loc[imposible, "minutos"] = pd.NA                             # error sin corrección: ausente

p99 = entrenamiento["minutos"].quantile(.99)                    # límite aprendido del entrenamiento
v["minutos_recortado"] = v["minutos"].clip(upper=p99)
```

La decisión depende del **uso**: para estimar la demanda total no conviene eliminar picos reales; para entrenar un modelo sensible a extremos (como una regresión lineal), recortar puede mejorar mucho el resultado.

{{< practicas "3.7" >}}

## 8. Normalización y categorización

Dos técnicas que el BOE cita expresamente para preparar los datos de entrenamiento:

**Normalización numérica**: poner las variables en escalas comparables. Muchos algoritmos (vecinos más próximos, K-medias, redes neuronales, regresiones con regularización) se basan en distancias o en el tamaño de los coeficientes: si una variable va de 0 a 10 000 y otra de 0 a 1, la primera domina. Las variantes principales son la **estandarización** a media cero y desviación típica uno y el **reescalado** a un rango; las estudiarás como variables sintéticas en la [UD04](/ud04-variables-y-particiones/).

**{{< g "categorizacion" "Categorización" >}}** (discretización): convertir una variable numérica en categorías por intervalos. Simplifica relaciones que no son lineales, reduce el efecto de los atípicos y produce variables más fáciles de explicar:

```python
v["duracion"] = pd.cut(v["minutos"], bins=[0, 10, 30, 60, 720],
                       labels=["muy corto", "corto", "medio", "largo"])
usuarios["edad_tramo"] = pd.cut(2026 - usuarios["nacimiento"], bins=[15, 25, 35, 50, 65, 100],
                                labels=["16-25", "26-35", "36-50", "51-65", "más de 65"])
```

Los intervalos pueden fijarse por **conocimiento del dominio** (los tramos de tarifa: 30 minutos incluidos), por **igual anchura** o por **igual frecuencia** (cuantiles, con `pd.qcut` o `KBinsDiscretizer(strategy="quantile")`). Categorizar pierde información: úsalo cuando el diseño lo pida o cuando la relación con la etiqueta vaya por tramos.

{{< practicas "3.8" >}}

## 9. Encadenar la limpieza

La limpieza completa de BiciTuria tiene dos partes:

- **Reglas fijas**, que no aprenden nada de los datos (convertir tipos, normalizar textos, corregir signos, eliminar duplicados exactos, marcar imposibles). Se escriben como funciones de pandas encadenadas con `.pipe()` y se aplican a todo el conjunto antes de dividirlo.
- **Pasos que aprenden** de los datos (imputar con la mediana, recortar al percentil 99, conocer las categorías). Se escriben con una **{{< g "canalizacion" "canalización" >}}** de scikit-learn, que se **ajusta** (`fit`) solo con el entrenamiento y se **aplica** (`transform`) igual a validación, test y datos futuros.

```python
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder

numericas = ["minutos", "km", "temp"]
categoricas = ["abono", "barrio_origen"]

preparar = ColumnTransformer([
    ("num", SimpleImputer(strategy="median", add_indicator=True), numericas),
    ("cat", Pipeline([("imp", SimpleImputer(strategy="constant", fill_value="desconocido")),
                      ("ohe", OneHotEncoder(handle_unknown="infrequent_if_exist", min_frequency=20))]),
     categoricas),
])
X_entrenamiento = preparar.fit_transform(entrenamiento)
X_test = preparar.transform(test)
```

Al final, se **comprueba** el resultado: se vuelven a pasar las reglas de pandera de la UD02 sobre los datos limpios (ahora no deberían fallar), se compara con la copia de referencia de BiciTuria y se guarda el registro de cuántas filas ha cambiado cada paso.

{{< ilustra id="ud03-tuberia" alt="La limpieza encadenada: tipos, duplicados, textos, ausentes y atípicos. Entra el fichero original, que no se toca, y sale uno limpio. Se puede repetir entera con datos nuevos." pie="El original no se toca: el limpio se puede volver a generar." >}}

{{< practicas "3.9" >}}

## Autoevaluación

{{< quiz >}}
- q: "Para predecir cuántos viajes saldrán de una estación en la próxima hora, ¿qué atributo hay que descartar?"
  options: ["La hora del día", "La temperatura prevista", "El destino de los viajes", "El día de la semana"]
  answer: 2
  explain: "El destino solo se conoce cuando el viaje ya ha ocurrido: no estará disponible al predecir."
- q: "En la columna género aparece «M». ¿Qué es lo correcto?"
  options: ["Convertirlo en «mujer»", "Convertirlo en «hombre»", "Marcarlo como ausente y documentar la ambigüedad", "Borrar a esas personas"]
  answer: 2
  explain: "Un valor ambiguo no se adivina."
- q: "Las personas mayores dejan más en blanco el año de nacimiento. ¿Qué mecanismo de ausencia es?"
  options: ["MCAR", "MAR", "MNAR", "Ninguno"]
  answer: 2
  explain: "La ausencia depende del propio valor que falta."
- q: "¿Por qué la mediana para imputar se calcula solo con el conjunto de entrenamiento?"
  options: ["Porque es más rápido", "Para que no se cuele información del test en la preparación", "Porque el test no tiene ausentes", "Porque lo exige pandas"]
  answer: 1
  explain: "Lo que se aprende de los datos se aprende solo del entrenamiento; si no, hay fuga."
- q: "Un sensor no envió la lectura de las 10:00. ¿Qué no hay que hacer?"
  options: ["Interpolar con las 9:00 y las 11:00", "Dejarlo ausente con un indicador", "Rellenarlo con 0 bicis", "Usar la mediana de esa hora en esa estación"]
  answer: 2
  explain: "Un 0 es un dato (estación vacía); el ausente es falta de dato."
- q: "¿Qué hace pd.cut(minutos, bins=[0, 10, 30, 60, 720])?"
  options: ["Elimina atípicos", "Categoriza los minutos en cuatro tramos", "Estandariza", "Ordena"]
  answer: 1
  explain: "Es una categorización (discretización) por intervalos fijados por el dominio."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud03-limpieza/ud03-juego/): quiz, parejas y caza de errores.
