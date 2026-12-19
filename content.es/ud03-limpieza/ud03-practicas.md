---
title: "UD03 · Prácticas"
weight: 2
bookToc: true
---

# UD03 · Prácticas

{{< ra "RA3:a,b" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [3.1 Elegir los atributos](#práctica-31--elegir-los-atributos) | Autónoma | ●●○ | 1,5 | RA3: a |
| [3.2 Tipos y formatos](#práctica-32--tipos-y-formatos) | Guiada | ●○○ | 1,5 | RA3: b |
| [3.3 Duplicados](#práctica-33--duplicados) | Guiada | ●○○ | 1 | RA3: b |
| [3.4 Textos y categorías](#práctica-34--textos-y-categorías) | Guiada | ●●○ | 2 | RA3: b |
| [3.5 Valores ausentes](#práctica-35--valores-ausentes) | Guiada | ●●○ | 2 | RA3: b |
| [3.6 Atípicos, normalización y categorización](#práctica-36--atípicos-normalización-y-categorización) | Guiada | ●●○ | 2 | RA3: b |
| [Tarea del proyecto · La limpieza reproducible](#tarea-del-proyecto--la-limpieza-reproducible) | Proyecto | ●●● | 2 | RA3: a, b |
| **Total** | | | **12 h** | |

---

## Práctica 3.1 · Elegir los atributos

{{< practica num="3.1" tipo="Autónoma" duracion="1,5 h" nivel="2" ra="RA3: a" teo="3.1" entorno="Python 3.12 · pandas · scikit-learn" entrega="informes/seleccion-atributos.md" >}}

{{< teoria "3.1" >}}

#### Objetivo

Identificar los atributos de los datos y seleccionarlos según las especificaciones del diseño y los resultados de las verificaciones.

#### Desarrollo

{{% steps %}}

1. **Especificaciones.** Parte de dos diseños: (A) predecir los viajes que saldrán de cada estación en la próxima hora; (B) agrupar a las personas abonadas según su forma de usar el servicio. Para cada uno, escribe qué información estará disponible en el momento de usar el modelo.
2. **Inventario.** Haz una tabla con todos los atributos de BiciTuria (y los que se pueden derivar fácilmente) con su tipo, su porcentaje de ausentes y su cardinalidad, tomados de tu informe de calidad.
3. **Candidatos automáticos.** Detecta atributos casi constantes con `VarianceThreshold`, parejas con correlación de Spearman mayor que 0,9 y la información mutua de cada atributo con los viajes por hora (`mutual_info_regression`).
4. **Decisión.** Para cada diseño, marca cada atributo como «se queda», «se transforma» o «se descarta» con su motivo (fuga, redundante, ausentes, sensible, sin información…).
5. **Variables sensibles.** Decide qué haces con género y edad en el diseño B y justifícalo.

{{% /steps %}}

#### Lista de comprobación

- [ ] Información disponible en cada diseño.
- [ ] Inventario de atributos con datos de calidad.
- [ ] Candidatos detectados con tres técnicas.
- [ ] Decisión motivada por atributo y diseño.

---

## Práctica 3.2 · Tipos y formatos

{{< practica num="3.2" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA3: b" teo="3.2 3.3" entorno="Python 3.12 · pandas · pytest" entrega="src/bicituria/limpieza/tipos.py + tests/test_tipos.py" >}}

{{< teoria "3.2" >}}

#### Objetivo

Aplicar técnicas de depuración para que cada atributo tenga su tipo y formato correctos.

#### Desarrollo

{{% steps %}}

1. **Fechas.** Escribe `arreglar_fechas(df, columnas)` que convierta las fechas con el formato ISO y, si falla, con el formato `dd/mm/aaaa hh:mm`. Cuenta cuántas se recuperan con el segundo formato y cuántas quedan sin convertir.
2. **Códigos postales.** Escribe `arreglar_cp(s)` que quite espacios y el `.0` final y deje solo los códigos de 5 cifras que existen en BiciTuria; los de 4 cifras, sin adivinar, a ausente. Prueba con un caso de cada tipo.
3. **Números.** Convierte `destino` a `Int64` y marca como ausentes las estaciones que no existen (0, 999).
4. **Categorías.** Convierte `abono` en categoría ordenada y `canal` en categoría.
5. **Registro.** Haz que cada función registre con `logging` cuántos valores cambia o deja ausentes.
6. **Pruebas.** Una prueba por función con un *DataFrame* pequeño.

{{% /steps %}}

#### Lista de comprobación

- [ ] Fechas en dos formatos convertidas.
- [ ] Códigos postales normalizados sin adivinar.
- [ ] Enteros con ausentes y categorías con orden.
- [ ] Registro de cambios y pruebas.

---

## Práctica 3.3 · Duplicados

{{< practica num="3.3" tipo="Guiada" duracion="1 h" nivel="1" ra="RA3: b" teo="3.4" entorno="Python 3.12 · pandas" entrega="src/bicituria/limpieza/duplicados.py" >}}

{{< teoria "3.3" >}}

#### Objetivo

Depurar los registros repetidos exactos, aproximados y por clave.

#### Desarrollo

{{% steps %}}

1. **Viajes.** Encuentra los viajes repetidos sin tener en cuenta el `id`, mira cinco ejemplos y elimínalos dejando el de menor `id`.
2. **Lecturas.** Encuentra las lecturas de sensor repetidas por (`estacion`, `ts`). Distingue las idénticas de las que tienen valores distintos y decide qué hacer con cada grupo.
3. **Aproximados.** Normaliza los nombres de las estaciones del CSV y del XML y comprueba si hay alguna escrita de dos formas.
4. **Comprobación.** Compara el número de viajes final con el de la copia de referencia y explica la diferencia, si la hay.

{{% /steps %}}

#### Lista de comprobación

- [ ] Duplicados exactos de viajes eliminados.
- [ ] Duplicados por clave de lecturas resueltos con criterio.
- [ ] Búsqueda de duplicados aproximados.
- [ ] Recuento comparado con la referencia.

---

## Práctica 3.4 · Textos y categorías

{{< practica num="3.4" tipo="Guiada" duracion="2 h" nivel="2" ra="RA3: b" teo="3.5" entorno="Python 3.12 · pandas" entrega="src/bicituria/limpieza/textos.py + tests/test_textos.py" >}}

{{< teoria "3.4" >}}

#### Objetivo

Aplicar técnicas de normalización y categorización a textos y variables categóricas.

#### Desarrollo

{{% steps %}}

1. **Género.** Normaliza las grafías con un diccionario explícito. Documenta qué haces con los valores ambiguos y con los vacíos.
2. **Codificación rota.** Escribe `arreglar_mojibake(texto)` y aplícala a los avisos. Comprueba que no estropea los textos que estaban bien.
3. **Avisos.** Crea `texto_limpio` (minúsculas, sin espacios dobles ni signos repetidos) y dos atributos nuevos: `en_mayusculas` (si el original estaba entero en mayúsculas) y `longitud`. Marca los avisos vacíos.
4. **Categoría del aviso.** Lista las categorías y su frecuencia. ¿Qué proporción no tiene categoría? Esos avisos serán los que un modelo tendrá que clasificar más adelante: no los rellenes.
5. **Agrupar raras.** Agrupa en «otras» las categorías con menos del 2 % de los casos y comprueba el resultado.
6. **Pruebas** de las funciones con casos difíciles (tildes, emojis, `None`).

{{% /steps %}}

#### Lista de comprobación

- [ ] Género normalizado y ambigüedades documentadas.
- [ ] Codificación rota corregida sin efectos secundarios.
- [ ] Texto limpio y atributos derivados.
- [ ] Categorías raras agrupadas y pruebas.

---

## Práctica 3.5 · Valores ausentes

{{< practica num="3.5" tipo="Guiada" duracion="2 h" nivel="2" ra="RA3: b" teo="3.6" entorno="Python 3.12 · pandas · scikit-learn" entrega="cuadernos/p3_5-ausentes.ipynb" >}}

{{< teoria "3.5" >}}

#### Objetivo

Aplicar y comparar técnicas de imputación de valores ausentes según su mecanismo.

#### Desarrollo

{{% steps %}}

1. **Mecanismo.** Para los km, el destino, el año de nacimiento y las bicis de las lecturas, estudia si la ausencia depende de otras variables (estación, mes, canal…) y clasifícala como MCAR, MAR o MNAR de forma razonada.
2. **Experimento.** Toma los viajes **sin** km ausentes, borra al azar un 10 % de los km y guarda los valores reales. Imputa con (a) la media, (b) la mediana, (c) la mediana por pareja origen-destino y (d) `KNNImputer` con minutos y estaciones. Calcula el error medio de cada técnica frente a los valores reales.
3. **Series.** Interpola las lecturas de sensor que faltan con huecos de hasta 2 horas y deja ausentes los más largos. ¿Cuántos quedan?
4. **Indicadores.** Añade una columna `km_faltaba` y comprueba si los viajes con km ausente se diferencian en algo de los demás.
5. **Decisión.** Elige una técnica para cada variable y justifícala.

{{% /steps %}}

#### Lista de comprobación

- [ ] Mecanismo de ausencia razonado para cuatro variables.
- [ ] Cuatro técnicas de imputación comparadas con su error.
- [ ] Interpolación limitada en series.
- [ ] Indicadores de ausencia y decisión final.

---

## Práctica 3.6 · Atípicos, normalización y categorización

{{< practica num="3.6" tipo="Guiada" duracion="2 h" nivel="2" ra="RA3: b" teo="3.7 3.8" entorno="Python 3.12 · pandas · NumPy · scikit-learn" entrega="cuadernos/p3_6-atipicos.ipynb" >}}

{{< teoria "3.6" >}}

#### Objetivo

Tratar los valores atípicos con criterio y aplicar normalización y categorización.

#### Desarrollo

{{% steps %}}

1. **Minutos negativos.** Comprueba con la diferencia entre fin e inicio cuáles son un signo cambiado y corrígelos.
2. **Imposibles.** Marca como ausentes los minutos fuera de 1-720 que no se puedan corregir y los años de nacimiento fuera de 1930-2010.
3. **Recortar o transformar.** Compara la distribución de los minutos original, recortada al percentil 99 y con `log1p`. ¿Cuál se parece más a una campana?
4. **Picos de demanda.** Localiza los días con más viajes y decide si son atípicos que hay que tratar o sucesos reales que hay que conservar.
5. **Categorización.** Crea `duracion` con tramos de tarifa (0-30, 30-60, más de 60 minutos) y `edad_tramo`. Prueba también 4 tramos de igual frecuencia con `qcut` y compara.
6. **Normalización.** Estandariza minutos y km y comprueba la media y la desviación del resultado.

{{% /steps %}}

#### Lista de comprobación

- [ ] Signos corregidos y valores imposibles marcados.
- [ ] Recorte frente a transformación comparados.
- [ ] Decisión sobre los picos reales.
- [ ] Categorizaciones por dominio y por frecuencia, y estandarización comprobada.

---

## Tarea del proyecto · La limpieza reproducible

{{< practica etiqueta="Proyecto" num="UD03" tipo="Proyecto" duracion="2 h" nivel="3" ra="RA3: a, b" teo="3.2 3.9" entorno="Python 3.12 · pandas · scikit-learn · pandera · pytest" entrega="src/bicituria/limpieza/limpiar.py y datos/limpio/" >}}

{{< teoria "3.P" >}}

Reúne en `src/bicituria/limpieza/limpiar.py` todas las funciones de esta unidad en una única función `limpiar(carpeta_bruto, carpeta_limpio)` que lea los datos brutos, aplique en orden las reglas fijas con `.pipe()`, guarde en `datos/limpio/` una tabla Parquet por entidad con los atributos seleccionados en la práctica 3.1 y escriba `informes/registro-limpieza.csv` con cuántas filas cambia o elimina cada paso. Al final debe validar el resultado con las reglas de pandera de la UD02 (que ahora deben pasar) y mostrar cuántos errores conocidos se han corregido frente a la copia de referencia. Se ejecuta con `uv run python -m bicituria.limpieza.limpiar`.
