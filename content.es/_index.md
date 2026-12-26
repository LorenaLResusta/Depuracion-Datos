---
title: "Depuración, limpieza y clasificación de datos"
weight: 1
bookToc: true
---

# Depuración, limpieza y clasificación de datos

> [!NOTE]
> **Este módulo pertenece al curso de especialización** **Aprendizaje automático: gestión de datos y entrenamiento** ([RD 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869)). No confundir con los otros dos cursos de IA: los tienes [más abajo](#los-cursos-de-especialización).

Apuntes y prácticas del módulo **5109 · Depuración, limpieza y clasificación de datos**, del curso de especialización de grado superior **Aprendizaje automático: gestión de datos y entrenamiento** (familia profesional Inteligencia Artificial y Data), establecido por el [Real Decreto 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869). 75 horas, 9 ECTS. Curso **2026/27**.

Los datos reales vienen sucios: fechas en dos formatos, duplicados, huecos, valores imposibles, categorías escritas de mil maneras. Y aunque estén limpios pueden ser **malos para entrenar** si no cubren todas las situaciones o están sesgados. Este módulo te enseña a **explorar** un conjunto de datos, a **verificar** su calidad con estadística, a **limpiarlo** con criterio y a **prepararlo** con las variables y las particiones que necesita un modelo de aprendizaje automático. Es la parte del trabajo que más tiempo ocupa en un proyecto real y la que más influye en el resultado.

| Característica | Valor |
|---|---|
| **Duración** | **75 horas** · 30 h de teoría y 45 h de prácticas |
| **Resultados de aprendizaje** | 3 (RA1 a RA3). Consulta la [guía](/guia/ra-ce/) |
| **Acceso al curso** | Técnico Superior en ASIR, DAM o DAW |
| **Profesorado** | Informática |
| **Lenguajes y herramientas** | Python 3.12 · pandas · matplotlib y seaborn · SciPy · scikit-learn · skrub · pandera · JupyterLab |
| **Proyecto común** | [BiciTuria](/guia/proyecto/): convertir los datos brutos del servicio de bicicleta compartida en conjuntos de entrenamiento fiables |

> [!NOTE]
> Este módulo da por sabido Python básico y algo de pandas. Si no has usado pandas nunca, empieza por el repaso de la [guía del entorno](/guia/entorno/). La estadística que hace falta (media, mediana, desviación, percentiles, correlación) se explica desde cero en la UD01 y la UD02.

## El hilo del módulo

```mermaid
flowchart LR
    A[Explorar<br/>estructura y<br/>problemas · UD01] --> B[Verificar<br/>calidad, cobertura<br/>y sesgo · UD02]
    B --> C[Limpiar<br/>y depurar · UD03]
    C --> D[Variables<br/>sintéticas y<br/>particiones · UD04]
    D --> E[(Conjuntos de<br/>entrenamiento,<br/>validación y test)]
```

## Unidades didácticas

<div class="sad-cards">
  <div class="sad-card"><span class="sad-card-ra">RA1 · 18 h</span><h3>UD01 · Conjuntos de datos y análisis exploratorio</h3><p>Dónde y cómo se guardan los conjuntos de datos, tipos de variables, entidades y relaciones, análisis exploratorio con pandas y gráficos, detección de errores, ausentes y atípicos, y ficha del conjunto.</p><div class="sad-card-links"><a href="ud01-conjuntos-y-aed/ud01-teoria/">Teoría</a> · <a href="ud01-conjuntos-y-aed/ud01-practicas/">Prácticas</a> · <a href="ud01-conjuntos-y-aed/ud01-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA2 · 17 h</span><h3>UD02 · Verificar la calidad con estadística</h3><p>Dimensiones de la calidad de los datos, estadística descriptiva, frecuencias y distribuciones, cobertura y representatividad, sesgo y desequilibrio, pruebas estadísticas, validación automática e informe de calidad.</p><div class="sad-card-links"><a href="ud02-calidad-estadistica/ud02-teoria/">Teoría</a> · <a href="ud02-calidad-estadistica/ud02-practicas/">Prácticas</a> · <a href="ud02-calidad-estadistica/ud02-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA3 · 20 h</span><h3>UD03 · Selección, limpieza y depuración</h3><p>Selección de atributos según el diseño, tipos y formatos, duplicados, textos y categorías, valores ausentes e imputación, atípicos, normalización y categorización, y canalizaciones de limpieza reproducibles.</p><div class="sad-card-links"><a href="ud03-limpieza/ud03-teoria/">Teoría</a> · <a href="ud03-limpieza/ud03-practicas/">Prácticas</a> · <a href="ud03-limpieza/ud03-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA3 · 20 h</span><h3>UD04 · Variables sintéticas y particiones</h3><p>Ingeniería de variables, estandarización a media cero y desviación uno, reescalado a un rango, codificación de categorías, variables de tiempo, medias móviles con ventanas deslizantes, fuga de datos y particiones de entrenamiento, validación y test.</p><div class="sad-card-links"><a href="ud04-variables-y-particiones/ud04-teoria/">Teoría</a> · <a href="ud04-variables-y-particiones/ud04-practicas/">Prácticas</a> · <a href="ud04-variables-y-particiones/ud04-juego/">Juego</a></div></div>
</div>

## Tu progreso

Cada unidad tiene un **juego** con tres retos: quiz, parejas y caza de errores. Complétalos para ganar su medalla y subir de nivel. Las marcas se guardan solo en este navegador.

{{< progreso >}}

## Relación entre unidades y resultados de aprendizaje

| Unidad | RA1 | RA2 | RA3 | Horas |
|---|:-:|:-:|:-:|--:|
| UD01 · Conjuntos de datos y análisis exploratorio | ● |  |  | 18 |
| UD02 · Verificar la calidad con estadística |  | ● |  | 17 |
| UD03 · Selección, limpieza y depuración |  |  | ● | 20 |
| UD04 · Variables sintéticas y particiones |  |  | ● | 20 |

## Los cursos de especialización

Este módulo es el tercer paso del curso: después de reunir los datos de BiciTuria en [Extracción, transformación y carga](https://lorenalresusta.github.io/ETL-Datos/), aquí los exploras, compruebas su calidad, los limpias y los preparas en conjuntos de entrenamiento, validación y test. En [Diseño y evaluación de modelos](https://lorenalresusta.github.io/Modelos-AA/) entrenarás con ellos.

Hay **tres cursos de especialización** relacionados con la inteligencia artificial. Son títulos distintos, cada uno con su real decreto, y se pueden cursar por separado. Este sitio forma parte de una serie de apuntes que cubre **solo los módulos que imparte el profesorado de Informática**.

| Curso de especialización | Real decreto | Familia profesional | Horas | ¿Incluye este módulo? |
|---|---|---|--:|:-:|
| Aprendizaje automático: gestión de datos y entrenamiento | [RD 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869) | Inteligencia Artificial y Data | 800 | **Sí** |
| Aprendizaje automático: instalación, despliegue y explotación de sistemas | [RD 184/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5870) | Inteligencia Artificial y Data | 540 | No |
| Inteligencia artificial y big data | [RD 279/2021](https://www.boe.es/buscar/act.php?id=BOE-A-2021-7686) | Informática y Comunicaciones | 600 | No |

Las horas son las del real decreto, con la formación en empresa incluida.

### Aprendizaje automático: gestión de datos y entrenamiento

[RD 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869), 800 h en total.

| Código | Módulo | Horas | Apuntes |
|---|---|--:|---|
| 5144 | Inteligencia artificial y aprendizaje automático | 45 | [abrir](https://lorenalresusta.github.io/IA-Aprendizaje-Automatico/) |
| 5104 | Extracción, transformación y carga de datos desde fuentes múltiples | 115 | [abrir](https://lorenalresusta.github.io/ETL-Datos/) |
| 5109 | Depuración, limpieza y clasificación de datos | 75 | **estás aquí** |
| 5134 | Diseño y evaluación de modelos basados en aprendizaje automático | 75 | [abrir](https://lorenalresusta.github.io/Modelos-AA/) |
| 5149 | Desarrollo de componentes software para sistemas de aprendizaje automático | 90 | [abrir](https://lorenalresusta.github.io/Componentes-AA/) |

### Aprendizaje automático: instalación, despliegue y explotación de sistemas

[RD 184/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5870), 540 h en total.

| Código | Módulo | Horas | Apuntes |
|---|---|--:|---|
| 5144 | Inteligencia artificial y aprendizaje automático | 45 | [abrir](https://lorenalresusta.github.io/IA-Aprendizaje-Automatico/) |
| 5170 | Instalación y mantenimiento de sistemas de aprendizaje automático | 65 | sin apuntes (Sistemas y Aplicaciones Informáticas) |
| 5171 | Despliegue de sistemas de aprendizaje automático | 70 | sin apuntes (Sistemas y Aplicaciones Informáticas) |
| 5172 | Explotación de servicios de procesamiento y analítica de datos | 90 | [abrir](https://lorenalresusta.github.io/Analitica-Datos/) |

### Inteligencia artificial y big data

[RD 279/2021](https://www.boe.es/buscar/act.php?id=BOE-A-2021-7686), 600 h en total (en la Comunitat Valenciana, el Decreto 95/2026 amplía los módulos a 90, 90, 210, 90 y 120 horas).

| Código | Módulo | Horas | Apuntes |
|---|---|--:|---|
| 5071 | Modelos de inteligencia artificial | 40 | [abrir](https://lorenalresusta.github.io/Modelos-IA/) |
| 5072 | Sistemas de aprendizaje automático | 50 | [abrir](https://lorenalresusta.github.io/Sistemas-AA/) |
| 5073 | Programación de inteligencia artificial | 110 | [abrir](https://lorenalresusta.github.io/Programacion-IA/) |
| 5074 | Sistemas de big data | 55 | sin apuntes (Sistemas y Aplicaciones Informáticas) |
| 5075 | Big data aplicado | 75 | sin apuntes (Sistemas y Aplicaciones Informáticas) |

