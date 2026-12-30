---
title: "UD02 · Teoría"
weight: 1
bookToc: true
---

# UD02 · Verificar la calidad con estadística

## Resumen del tema

En la UD01 encontraste errores a simple vista. Ahora toca **medir**: cuántos datos faltan, cuántos incumplen las reglas, si la distribución de cada variable es la esperada, si el conjunto **cubre** todas las situaciones en las que se usará el modelo y si está **sesgado** hacia algún grupo. Con estadística y código conviertes la impresión de «estos datos están regular» en cifras que permiten decidir qué atributos usar, qué limpiar y qué datos faltan. Y lo documentas en un informe de calidad.

{{< ra "RA2:a,b,c" >}}

> [!TIP]
> **Desde cero.** Una encuesta a la salida de un gimnasio sobre cuánto deporte hace la gente puede no tener ni una respuesta mal escrita y aun así estar completamente equivocada: solo ha preguntado a quien va al gimnasio. La calidad de unos datos no es solo que no tengan errores, sino que **representen bien** aquello sobre lo que vas a decidir.

### Objetivos de aprendizaje

- Describir las dimensiones de la calidad de los datos y las técnicas estadísticas para verificarlas.
- Calcular frecuencias y distribuciones para evaluar un conjunto de datos.
- Detectar la falta de cobertura, la falta de representatividad, el desequilibrio y el sesgo.
- Comparar distribuciones con pruebas estadísticas y detectar la deriva.
- Automatizar las comprobaciones de calidad con reglas de validación.
- Documentar el resultado de las verificaciones para tomar decisiones de diseño.

---

## 1. Las dimensiones de la calidad

La **{{< g "calidad" "calidad de los datos" >}}** es el grado en que sirven para su uso. La norma **ISO/IEC 25012** propone un modelo con quince características; las más usadas en la práctica son estas:

| Dimensión | Pregunta | Ejemplo en BiciTuria | Cómo se mide |
|---|---|---|---|
| **{{< g "completitud" "Completitud" >}}** | ¿Están todos los valores y todos los registros? | km vacíos; horas sin lectura de sensor | % de no nulos; registros esperados frente a presentes |
| **{{< g "validez" "Validez" >}}** | ¿Cumplen tipo, formato y rango? | nacimiento 2031; código postal `6020` | % que pasa cada regla |
| **Exactitud** | ¿Se corresponden con la realidad? | la capacidad de una estación no coincide con la del catálogo | comparación con una fuente de referencia |
| **{{< g "consistencia" "Consistencia" >}}** | ¿Se contradicen los datos entre sí? | `fin` anterior a `inicio`; bicis + anclajes ≠ capacidad | % que cumple reglas entre columnas o tablas |
| **Unicidad** | ¿Hay registros repetidos? | el mismo viaje dos veces | % de duplicados |
| **Actualidad** | ¿Están al día para el uso previsto? | catálogo de estaciones de hace dos años | antigüedad del dato frente a la necesaria |

Cada dimensión se convierte en un **indicador** (un porcentaje) que se puede seguir en el tiempo y comparar con un **umbral**: por ejemplo, «el 99 % de los viajes debe tener km».

```python
def completitud(df):
    return (1 - df.isna().mean()).round(4).sort_values()

def validez(serie, regla):
    return regla(serie.dropna()).mean()

print(completitud(viajes))
print(validez(usuarios["nacimiento"], lambda s: s.between(1930, 2010)))
```

{{< practicas "2.1" >}}

## 2. Verificar con estadística

Las técnicas estadísticas de verificación de la calidad técnica tienen tres objetivos: **resumir** cada variable para ver si su comportamiento es el esperado, **comparar** con una referencia (otra fuente, un periodo anterior, la población real) y **cuantificar** la incertidumbre de lo que concluimos.

| Técnica | Qué verifica | Herramienta |
|---|---|---|
| Estadística descriptiva por columna | rangos, centro, dispersión, valores imposibles | `describe()`, cuantiles |
| Frecuencias y distribuciones | categorías raras, picos, huecos, forma | `value_counts()`, histogramas |
| Tablas cruzadas | cobertura de combinaciones, relaciones esperadas | `pd.crosstab` |
| Comparación con referencia | representatividad, exactitud | proporciones, prueba {{< g "chi2" "chi cuadrado" >}} |
| Comparación entre periodos | estabilidad y {{< g "deriva" "deriva" >}} | prueba de Kolmogórov-Smirnov, índice PSI |
| Reglas de validación | validez y consistencia, de forma automática | pandera, aserciones |

La regla de oro es **verificar por grupos**, no solo en total: un 2 % de km vacíos puede estar repartido al azar o concentrado en una sola estación, y la decisión que hay que tomar es muy distinta.

```python
print(viajes.groupby("origen")["km"].apply(lambda s: s.isna().mean()).sort_values().tail())
```

{{< practicas "2.2" >}}

## 3. Frecuencias y distribuciones

La **frecuencia** de un valor es cuántas veces aparece; la **frecuencia relativa**, en qué proporción. La **{{< g "distribucion" "distribución" >}}** de una variable es el conjunto de sus valores con sus frecuencias. Para la calidad interesan:

- **Categorías con muy pocos casos**: pueden ser errores de escritura («Mujer » con espacio) o grupos reales con pocos datos, sobre los que un modelo aprenderá mal.
- **Concentraciones sospechosas**: muchos nacimientos en 1900 o en 2000 (valores por defecto de un formulario), muchas lecturas exactamente iguales (un sensor bloqueado).
- **Huecos**: días o franjas horarias sin datos, que suelen indicar caídas de un sistema.
- **Forma**: varias modas (dos tipos de viaje mezclados), colas largas, valores acumulados en un límite (recortes).

```python
fr = usuarios["genero"].value_counts(dropna=False)
print(pd.DataFrame({"n": fr, "%": (fr / fr.sum() * 100).round(2)}))

por_dia = viajes.set_index("inicio_dt").resample("D").size()
print(por_dia[por_dia == 0])          # días sin ningún viaje registrado
```

La función de distribución acumulada (`sns.ecdfplot`) es muy útil para comparar dos grupos o dos periodos: se ve de un vistazo si una curva está desplazada respecto a la otra.

{{< practicas "2.3" >}}

## 4. Cobertura y representatividad

La **{{< g "cobertura" "cobertura" >}}** responde a: ¿hay datos de **todas** las situaciones en las que se usará el modelo? Un modelo que predice la demanda de bicis solo sabe de lo que ha visto. Si no hay datos de agosto con lluvia, o de una estación abierta hace un mes, sus predicciones ahí serán poco fiables.

Se comprueba con **tablas cruzadas** de las variables que definen las situaciones y buscando las celdas vacías o casi vacías:

```python
viajes["mes"] = viajes["inicio_dt"].dt.month
cob = pd.crosstab(viajes["origen"], viajes["mes"])
print((cob < 20).sum().sum(), "combinaciones estación-mes con menos de 20 viajes")
```

La **representatividad** responde a: ¿los datos se reparten como la población sobre la que vamos a decidir? Se compara la distribución de la muestra con la de una **referencia** externa. Por ejemplo, la proporción de personas abonadas por código postal frente a la población de cada zona según el padrón. La **prueba chi cuadrado** de bondad de ajuste dice si las diferencias son demasiado grandes para ser casualidad:

```python
from scipy.stats import chisquare

# población por código postal (padrón ficticio de BiciTuria, en miles)
padron = pd.Series({"46001": 18, "46002": 15, "46004": 22, "46005": 20, "46010": 35, "46011": 30,
                    "46015": 38, "46018": 33, "46020": 40, "46022": 36, "46024": 28, "46025": 31})
obs = cp_normalizado.value_counts()          # códigos postales ya corregidos (UD03)
obs = obs.reindex(padron.index, fill_value=0)
esperado = padron / padron.sum() * obs.sum()
print(chisquare(obs, esperado))     # valor p muy pequeño: la muestra no se reparte como la población
```

Un valor p pequeño (por convenio, menor que 0,05) indica que la diferencia no se explica por azar. Eso no dice si es **grave**: con miles de datos, cualquier diferencia mínima sale significativa. Hay que mirar también **cuánto** se diferencian las proporciones.

{{< ilustra id="ud02-cobertura" alt="Reparto por barrios en la ciudad y en los datos. En la ciudad son 40, 35 y 25 por ciento. En los datos, 70, 25 y 5. El barrio del oeste casi no aparece: el modelo no aprenderá sobre él." pie="El oeste es la cuarta parte de la ciudad y casi no está en los datos." >}}

{{< practicas "2.4" >}}

## 5. Sesgo y desequilibrio

Un **{{< g "sesgo" "sesgo" >}}** en los datos es una diferencia **sistemática** entre lo que representan y la realidad. Los más frecuentes:

| Sesgo | Qué ocurre | En BiciTuria |
|---|---|---|
| De selección | la muestra no se elige al azar | solo hay sensores en 10 estaciones, las del centro |
| De supervivencia | solo quedan los casos que «sobreviven» a un filtro | solo se analizan las personas que siguen abonadas |
| De medida | el instrumento mide distinto según el caso | los avisos por la app se categorizan y los telefónicos no |
| Histórico | los datos reflejan decisiones injustas del pasado | había menos estaciones en la periferia, así que hay menos viajes allí |
| Variable proxy | una variable «neutra» sustituye a una sensible | el código postal sustituye al nivel de renta o al origen |

El **{{< g "desequilibrio" "desequilibrio de clases" >}}** es un caso particular: si queremos predecir cuándo una estación se queda vacía y solo ocurre en el 5 % de las horas, un modelo que responda siempre «no se vacía» acierta el 95 % y no sirve para nada. Detectarlo es tan simple como mirar la frecuencia de la etiqueta, también **por grupo**:

```python
ocup["vacia"] = ocup["bicis"] == 0
print(ocup["vacia"].mean())
print(ocup.groupby("estacion")["vacia"].mean().sort_values())
```

Para detectar sesgos hay que **cruzar** las variables sensibles (edad, género, zona) con la cobertura y con la etiqueta: ¿hay los mismos datos de cada grupo? ¿la etiqueta se reparte igual? El Reglamento europeo de IA (artículo 10) obliga a examinar los conjuntos de entrenamiento de los sistemas de alto riesgo para detectar sesgos que puedan afectar a la salud, la seguridad o los derechos fundamentales, y a tomar medidas para corregirlos.

{{< animacion titulo="Cobertura: el modelo solo sabe de lo que ha visto" alto="280" >}}
nodos:
  - {id: t, x: 340, y: 30, t: "Viajes por barrio y franja horaria", forma: texto, w: 400, h: 20}
  - {id: c1, x: 200, y: 90, t: "Centro · día", sub: "41 200 viajes", forma: caja, w: 150, h: 50, c: 2}
  - {id: c2, x: 380, y: 90, t: "Centro · noche", sub: "6 100 viajes", forma: caja, w: 150, h: 50, c: 2}
  - {id: p1, x: 200, y: 170, t: "Periferia · día", sub: "9 800 viajes", forma: caja, w: 150, h: 50, c: 1}
  - {id: p2, x: 380, y: 170, t: "Periferia · noche", sub: "140 viajes", forma: caja, w: 150, h: 50, c: 1}
  - {id: m, x: 340, y: 245, t: "", forma: texto, w: 600, h: 20}
flechas: []
pasos:
  - texto: "Cruzamos dos variables que definen situaciones distintas: la zona y la franja horaria. Los números son un ejemplo ilustrativo."
    mostrar: [t, c1, m]
    cambiar: {m: "Tabla cruzada zona × franja"}
  - texto: "De día en el centro hay muchísimos datos: el modelo aprenderá bien."
    mostrar: [c2, p1]
    resaltar: [c1]
    cambiar: {m: "Celdas bien cubiertas"}
  - texto: "Pero de noche en la periferia apenas hay 140 viajes. Las predicciones para esa situación serán **poco fiables**, aunque el modelo tenga un buen acierto global."
    mostrar: [p2]
    resaltar: [p2]
    cambiar: {m: "Falta de cobertura"}
  - texto: "Opciones: conseguir más datos, agrupar situaciones parecidas, avisar de que el modelo no sirve ahí o **documentarlo** en el informe para que quien diseñe el modelo decida."
    cambiar: {m: "Decidir y documentar"}
{{< /animacion >}}

{{< practicas "2.5" >}}

## 6. Comparar distribuciones y detectar la deriva

Muchas verificaciones consisten en **comparar dos distribuciones**: la muestra con la población, el entrenamiento con el test, este mes con el anterior. Las herramientas más usadas:

| Herramienta | Para | Resultado |
|---|---|---|
| **Prueba de Kolmogórov-Smirnov** (`scipy.stats.ks_2samp`) | dos muestras de una variable numérica | estadístico D (máxima distancia entre las distribuciones acumuladas) y valor p |
| **Prueba chi cuadrado** (`chisquare`, `chi2_contingency`) | frecuencias de categorías | estadístico y valor p |
| **Índice de estabilidad de la población (PSI)** | seguimiento de la deriva en producción | número: < 0,1 estable, 0,1-0,25 cambio moderado, > 0,25 cambio importante (umbrales de uso habitual, no una norma) |

Una **{{< g "hipotesis" "prueba de hipótesis" >}}** parte de una suposición (la hipótesis nula: «las dos muestras vienen de la misma distribución») y calcula el **valor p**: la probabilidad de observar una diferencia como la de los datos, o mayor, si la suposición fuera cierta.

```python
from scipy.stats import ks_2samp
import numpy as np

ene = viajes.loc[viajes["mes"] == 1, "minutos"].dropna()
jul = viajes.loc[viajes["mes"] == 7, "minutos"].dropna()
print(ks_2samp(ene, jul))

def psi(ref, act, bins=10):
    cortes = np.unique(np.quantile(ref, np.linspace(0, 1, bins + 1)))
    r = np.histogram(ref, cortes)[0] / len(ref) + 1e-6
    a = np.histogram(act.clip(cortes[0], cortes[-1]), cortes)[0] / len(act) + 1e-6
    return float(np.sum((a - r) * np.log(a / r)))
```

La **deriva** importa porque un modelo entrenado con los datos de 2026 se usará en 2027: si abren estaciones nuevas o cambian las tarifas, los datos cambian y el modelo empeora sin avisar. Medir la deriva es una tarea continua que se automatiza en producción.

{{< ilustra id="ud02-deriva" alt="Dos distribuciones de la duración de los viajes. La de enero tiene el centro en 12 minutos; la de junio se ha movido a 20. Un modelo entrenado con enero ya no describe junio." pie="La forma es parecida, pero se ha movido: eso es deriva." >}}

{{< practicas "2.6" >}}

## 7. Automatizar las comprobaciones

Las verificaciones hechas a mano en un cuaderno se olvidan. Lo profesional es escribirlas como **reglas** que se ejecutan solas cada vez que llegan datos nuevos y fallan de forma visible. La biblioteca **pandera** permite declarar el esquema esperado de un *DataFrame*:

```python
import pandera.pandas as pa

esquema_usuarios = pa.DataFrameSchema({
    "id": pa.Column(int, unique=True),
    "nacimiento": pa.Column(int, pa.Check.in_range(1930, 2010)),
    "genero": pa.Column(str, pa.Check.isin(["mujer", "hombre", "no binario", "prefiero no decirlo"]),
                        nullable=True),
    "abono": pa.Column(str, pa.Check.isin(["anual", "mensual", "ocasional"])),
    "cp": pa.Column(str, pa.Check.str_matches(r"^46\d{3}$")),
})

try:
    esquema_usuarios.validate(usuarios, lazy=True)       # lazy: recoge todos los fallos
except pa.errors.SchemaErrors as e:
    print(e.failure_cases.groupby(["column", "check"]).size())
```

Con los datos de BiciTuria, esa validación encuentra cientos de códigos postales y decenas de géneros y años de nacimiento que no cumplen las reglas. Las reglas entre columnas (que `fin` sea posterior a `inicio`) se escriben como comprobaciones del *DataFrame* entero (`checks=[pa.Check(lambda df: df["fin"] > df["inicio"])]`).

Otras herramientas del mismo tipo son Great Expectations, Soda o las pruebas de dbt. Lo importante no es la herramienta sino la idea: **las expectativas sobre los datos se escriben, se versionan y se comprueban**, igual que las pruebas del código.

{{< practicas "2.7" >}}

## 8. Documentar y decidir

El resultado de las verificaciones se recoge en un **informe de calidad** que sirve para tomar **decisiones de diseño** sobre la selección y el uso del conjunto en el modelado. Una estructura útil:

1. **Alcance**: qué tablas, qué periodo, qué versión de los datos.
2. **Indicadores por dimensión**: completitud, validez, consistencia y unicidad de cada variable, con su umbral y si lo cumple.
3. **Distribuciones**: lo más relevante de cada variable clave, con gráficos.
4. **Cobertura y representatividad**: combinaciones con pocos datos y comparación con la población.
5. **Sesgos y desequilibrios** detectados, con su posible efecto.
6. **Recomendaciones**: qué atributos usar, cuáles descartar y por qué; qué limpiar y cómo; qué datos habría que conseguir; en qué situaciones el modelo no debería usarse.

| Hallazgo | Decisión posible |
|---|---|
| Una variable con un 60 % de ausentes | descartarla o crear un indicador «falta el dato» |
| Una categoría con 10 casos | agruparla en «otras» o conseguir más datos |
| Solo hay sensores en estaciones del centro | no usar el modelo de vaciado en la periferia, o advertirlo |
| Clase muy desequilibrada | particiones estratificadas y métricas adecuadas (UD04 y módulo de Modelos) |
| Deriva entre semestres | entrenar con datos recientes o con todo el año ponderado |

Las recomendaciones del informe son el punto de partida de la [UD03](/ud03-limpieza/).

{{< practicas "2.8" >}}

## Autoevaluación

{{< quiz >}}
- q: "Un viaje tiene la hora de fin anterior a la de inicio. ¿Qué dimensión de la calidad incumple?"
  options: ["Completitud", "Consistencia", "Actualidad", "Unicidad"]
  answer: 1
  explain: "Dos valores del mismo registro se contradicen entre sí."
- q: "Un conjunto no tiene ni un error de formato, pero casi no incluye datos de viajes nocturnos. ¿Qué problema tiene?"
  options: ["De validez", "De cobertura", "De unicidad", "Ninguno"]
  answer: 1
  explain: "Faltan ejemplos de una situación en la que se usará el modelo."
- q: "La prueba chi cuadrado compara la proporción de personas por código postal con el padrón y da p = 0,0001. ¿Qué se concluye?"
  options: ["Que los datos son correctos", "Que la muestra no se reparte como la población; hay que ver cuánto y dónde", "Que hay que borrar los datos", "Que el padrón está mal"]
  answer: 1
  explain: "El valor p indica que la diferencia no es casualidad; su importancia práctica se mira en las proporciones."
- q: "Solo el 5 % de las horas una estación está vacía. Un modelo que dice siempre «no se vacía» acierta el 95 %. ¿Qué fenómeno es?"
  options: ["Deriva", "Desequilibrio de clases", "Sesgo de medida", "Fuga de datos"]
  answer: 1
  explain: "La clase de interés es minoritaria y el acierto global engaña."
- q: "¿Qué herramienta compara la distribución de los minutos de enero y de julio?"
  options: ["Chi cuadrado de bondad de ajuste", "Prueba de Kolmogórov-Smirnov de dos muestras", "value_counts", "Una regla de pandera"]
  answer: 1
  explain: "KS compara dos muestras de una variable numérica."
- q: "¿Por qué conviene escribir las comprobaciones de calidad como reglas con pandera?"
  options: ["Porque son más rápidas", "Porque se ejecutan solas con cada dato nuevo, fallan de forma visible y quedan versionadas", "Porque corrigen los datos", "Porque lo exige el BOE"]
  answer: 1
  explain: "Las expectativas sobre los datos se tratan como pruebas del código."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud02-calidad-estadistica/ud02-juego/): quiz, parejas y caza de errores.
