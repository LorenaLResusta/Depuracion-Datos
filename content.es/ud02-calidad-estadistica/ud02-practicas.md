---
title: "UD02 · Prácticas"
weight: 2
bookToc: true
---

# UD02 · Prácticas

{{< ra "RA2:a,b,c" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [2.1 La calidad, dimensión a dimensión](#práctica-21--la-calidad-dimensión-a-dimensión) | Guiada | ●○○ | 2 | RA2: a, b |
| [2.2 Frecuencias y distribuciones](#práctica-22--frecuencias-y-distribuciones) | Guiada | ●○○ | 1,5 | RA2: b |
| [2.3 Cobertura y sesgo](#práctica-23--cobertura-y-sesgo) | Autónoma | ●●○ | 2 | RA2: b |
| [2.4 Comparar muestras y detectar la deriva](#práctica-24--comparar-muestras-y-detectar-la-deriva) | Guiada | ●●○ | 1,5 | RA2: a, b |
| [2.5 Reglas de calidad automáticas](#práctica-25--reglas-de-calidad-automáticas) | Guiada | ●●○ | 1,5 | RA2: a |
| [Tarea del proyecto · El informe de calidad](#tarea-del-proyecto--el-informe-de-calidad) | Proyecto | ●●○ | 1,5 | RA2: a, b, c |
| **Total** | | | **10 h** | |

---

## Práctica 2.1 · La calidad, dimensión a dimensión

{{< practica num="2.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA2: a, b" teo="2.1 2.2" entorno="Python 3.12 · pandas" entrega="src/bicituria/limpieza/calidad.py + cuadernos/p2_1-dimensiones.ipynb" >}}

{{< teoria "2.1" >}}

#### Objetivo

Aplicar técnicas estadísticas para medir la calidad técnica de los datos en cada una de sus dimensiones.

#### Desarrollo

{{% steps %}}

1. **Funciones.** Escribe en `calidad.py` una función por dimensión (`completitud`, `validez`, `consistencia`, `unicidad`) que reciba un *DataFrame* y devuelva una tabla de indicadores en porcentaje.
2. **Reglas del dominio.** Define las reglas de validez y consistencia de `usuarios`, `viajes` y `ocupacion` (las de la práctica 1.4 te sirven de partida) como un diccionario `{nombre: función}`.
3. **Indicadores.** Calcula todos los indicadores de las tres tablas y fija un umbral razonable para cada uno. Marca los que no lo cumplen.
4. **Por grupos.** Repite la completitud de `km` y `destino` por estación de origen y por mes. ¿Los ausentes están repartidos al azar o concentrados?
5. **Exactitud.** Compara la capacidad de las estaciones en `estaciones.csv` y en `catalogo.xml` y las bicis + anclajes de cada lectura con la capacidad.
6. **Prueba.** Escribe en `tests/` una prueba para cada función con un *DataFrame* pequeño del que sabes el resultado.

{{% /steps %}}

#### Lista de comprobación

- [ ] Funciones de indicadores con pruebas.
- [ ] Reglas del dominio para tres tablas.
- [ ] Indicadores con umbrales.
- [ ] Análisis por grupos y comprobación de exactitud.

---

## Práctica 2.2 · Frecuencias y distribuciones

{{< practica num="2.2" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA2: b" teo="2.3" entorno="Python 3.12 · pandas · seaborn" entrega="cuadernos/p2_2-distribuciones.ipynb" >}}

{{< teoria "2.2" >}}

#### Objetivo

Evaluar la calidad de los datos a partir de frecuencias y distribuciones.

#### Desarrollo

{{% steps %}}

1. **Categorías raras.** Para cada variable categórica, lista las categorías con menos del 1 % de los casos y clasifícalas en «error de escritura» o «grupo real pequeño».
2. **Concentraciones.** Busca valores que se repiten de forma sospechosa: años de nacimiento, minutos redondos, lecturas de sensor idénticas varias horas seguidas.
3. **Huecos.** Recuento de viajes por día y de lecturas por estación y hora. Lista los días y las horas sin datos.
4. **Forma.** Compara con `ecdfplot` los minutos por tipo de abono y por estación del año. ¿Qué grupos se comportan distinto?
5. **Conclusión.** Tres hallazgos que cambien la forma de usar los datos.

{{% /steps %}}

#### Lista de comprobación

- [ ] Categorías raras clasificadas.
- [ ] Concentraciones sospechosas localizadas.
- [ ] Huecos temporales listados.
- [ ] Comparación de distribuciones y conclusiones.

---

## Práctica 2.3 · Cobertura y sesgo

{{< practica num="2.3" tipo="Autónoma" duracion="2 h" nivel="2" ra="RA2: b" teo="2.4 2.5" entorno="Python 3.12 · pandas · SciPy" entrega="cuadernos/p2_3-cobertura-sesgo.ipynb" >}}

{{< teoria "2.3" >}}

#### Objetivo

Detectar la cobertura y el sesgo de un conjunto de datos con cálculos estadísticos de frecuencias y distribuciones.

#### Desarrollo

{{% steps %}}

1. **Cobertura.** Tabla cruzada de viajes por estación de origen y mes, y por barrio y franja horaria (madrugada, mañana, tarde, noche). Cuenta las celdas con menos de 20 viajes y dibuja el mapa de calor.
2. **Sensores.** ¿Qué barrios tienen estaciones con sensor y cuáles no? ¿Qué implica para un modelo de vaciado?
3. **Representatividad.** Con los códigos postales corregidos a mano de forma provisional, compara la distribución de personas abonadas con el padrón ficticio de la teoría con chi cuadrado y con la diferencia de proporciones. ¿Qué zonas están infrarrepresentadas?
4. **Desequilibrio.** Calcula la proporción de horas con la estación vacía, en total y por estación, y la proporción de avisos de cada categoría.
5. **Sesgo por grupos.** Cruza género y edad (en tramos) con el número de viajes y el tipo de abono. ¿Hay grupos con muy pocos datos? ¿Qué pasaría si un modelo decidiera promociones a partir de estos datos?
6. **Variables proxy.** Comprueba si el código postal permite adivinar el tipo de abono. Explica por qué eso podría ser un problema.

{{% /steps %}}

#### Lista de comprobación

- [ ] Cobertura por estación-mes y barrio-franja.
- [ ] Representatividad frente al padrón con prueba estadística.
- [ ] Desequilibrios de las etiquetas.
- [ ] Sesgos por grupo y variables proxy analizados.

---

## Práctica 2.4 · Comparar muestras y detectar la deriva

{{< practica num="2.4" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA2: a, b" teo="2.6" entorno="Python 3.12 · SciPy · NumPy" entrega="src/bicituria/limpieza/deriva.py" >}}

{{< teoria "2.4" >}}

#### Objetivo

Aplicar pruebas estadísticas para comparar distribuciones y vigilar la estabilidad de los datos.

#### Desarrollo

{{% steps %}}

1. **KS.** Compara los minutos y los km del primer y el segundo semestre con Kolmogórov-Smirnov. Interpreta el estadístico y el valor p.
2. **Chi cuadrado.** Compara el reparto de viajes por tipo de abono entre semestres con `chi2_contingency`.
3. **PSI.** Implementa la función `psi()` de la teoría y calcúlala mes a mes respecto a enero para minutos, km y temperatura. Dibuja la evolución.
4. **Tamaño.** Repite el KS con muestras de 100, 1 000 y 10 000 viajes. ¿Qué pasa con el valor p? ¿Qué enseña esto sobre la significación estadística con muchos datos?
5. **Función.** Deja en `deriva.py` una función `informe_deriva(ref, actual, columnas)` que devuelva una tabla con KS, PSI y una etiqueta (estable, moderada, importante).

{{% /steps %}}

#### Lista de comprobación

- [ ] Pruebas KS y chi cuadrado interpretadas.
- [ ] PSI mensual calculado y dibujado.
- [ ] Efecto del tamaño de muestra explicado.
- [ ] Función de informe de deriva.

---

## Práctica 2.5 · Reglas de calidad automáticas

{{< practica num="2.5" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA2: a" teo="2.7" entorno="Python 3.12 · pandera · pytest" entrega="src/bicituria/limpieza/reglas.py + tests/test_reglas.py" >}}

{{< teoria "2.5" >}}

#### Objetivo

Escribir código que verifique automáticamente los atributos de un conjunto de datos.

#### Desarrollo

{{% steps %}}

1. **Esquemas.** Escribe en `reglas.py` un esquema pandera para `usuarios`, `viajes` y `ocupacion` con tipos, rangos, listas de valores, unicidad y expresiones regulares.
2. **Reglas entre columnas.** Añade comprobaciones de consistencia: fin posterior a inicio, bicis + anclajes igual a la capacidad, origen y destino en el catálogo.
3. **Validar.** Valida los datos brutos con `lazy=True` y resume los fallos por columna y regla. Valida después la copia de referencia: no debería fallar nada (si falla, la regla está mal).
4. **Integración.** Escribe una prueba de pytest que valide un fichero y falle si se supera un porcentaje de errores.
5. **Comparación.** Compara los recuentos de pandera con los de tus funciones de la práctica 2.1.

{{% /steps %}}

#### Lista de comprobación

- [ ] Esquemas de tres tablas con reglas de columna.
- [ ] Reglas entre columnas y tablas.
- [ ] Validación de los datos brutos y de la referencia.
- [ ] Prueba automatizada con umbral.

---

## Tarea del proyecto · El informe de calidad

{{< practica etiqueta="Proyecto" num="UD02" tipo="Proyecto" duracion="1,5 h" nivel="2" ra="RA2: a, b, c" teo="2.8" entorno="Markdown · Python 3.12" entrega="informes/calidad.md y src/bicituria/limpieza/reglas.py" >}}

{{< teoria "2.P" >}}

Redacta `informes/calidad.md` con la estructura de la teoría: alcance, indicadores por dimensión con sus umbrales, distribuciones clave, cobertura y representatividad, sesgos y desequilibrios y, sobre todo, **recomendaciones** concretas para la limpieza y el modelado (qué atributos usar o descartar y por qué, qué tratamiento dar a cada problema, en qué situaciones no debería usarse un modelo entrenado con estos datos). Las cifras deben salir de tus funciones y reglas, que se ejecutan con un único script. Añade a la ficha del conjunto de datos un enlace a este informe.
