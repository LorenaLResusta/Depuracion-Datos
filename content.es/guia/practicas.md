---
title: "Prácticas y evaluación"
weight: 7
bookToc: true
---

# Cómo son las prácticas y la evaluación

## Tipos de práctica

| Tipo | Cómo es | Qué se valora |
|---|---|---|
| **Guiada** | pasos detallados; aprendes la técnica | que funcione y que entiendas lo que has hecho |
| **Autónoma** | un enunciado y unos requisitos; decides tú cómo | diseño, código limpio y conclusiones |
| **Reto** | un problema abierto, a veces con trampas escondidas en los datos | razonamiento y explicación de la solución |
| **Proyecto** | la tarea de BiciTuria de cada unidad | integración con lo anterior y documentación |

Cada práctica tiene una ficha con su duración, dificultad (●○○ a ●●●), los criterios de evaluación que trabaja y qué se entrega. Al principio de cada práctica tienes los apartados de teoría que necesitas, y al final de cada apartado de teoría, las prácticas donde se aplica.

## Qué debe tener una entrega

- Un **cuaderno Jupyter** (`cuadernos/...ipynb`) que se ejecuta de principio a fin con *Kernel → Restart & Run All* sin errores, con una celda de texto antes de cada bloque de código que explica qué se hace y por qué.
- Cuando la práctica produce código reutilizable, una función en `src/bicituria/limpieza/` con al menos una prueba en `tests/`.
- Un **informe** en Markdown (`informes/...md`) con las gráficas y las decisiones tomadas: qué se ha encontrado, qué se ha hecho con ello y por qué.
- Los datos generados nunca se suben al repositorio: se regeneran con `bicituria.py` y tu código.

> [!CAUTION]
> Nunca subas a un repositorio datos personales reales, claves de API ni contraseñas. Los datos de BiciTuria son sintéticos precisamente para que puedas compartirlos sin riesgo. Las credenciales van en un fichero `.env` que está en `.gitignore`.

## Evaluación

La nota de cada RA sale de las prácticas, de la tarea del proyecto y de una prueba práctica. El peso de cada RA es proporcional a las horas en que se trabaja:

| RA | Peso |
|---|--:|
| RA1 · Estructura y AED | 24 % |
| RA2 · Verificación estadística | 23 % |
| RA3 · Selección, limpieza y particiones | 53 % |

Dentro de cada RA: **prácticas 40 %**, **tarea del proyecto 20 %** y **prueba práctica 40 %**. Para superar el módulo hay que tener aprobados todos los RA.

> [!NOTE]
> El uso de asistentes de IA (que, al fin y al cabo, son el objeto de estudio de este curso) está permitido si se declara en el `README.md` qué se les pidió y se sabe explicar cada línea en la revisión. Un cuaderno que funciona pero que no sabes defender no se da por bueno.
