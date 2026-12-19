---
title: "Entorno de trabajo"
weight: 4
bookToc: true
---

# Entorno de trabajo

## Lo que necesitas

Todo el curso funciona **en tu ordenador, sin cuentas en la nube ni tarjeta de crédito**. Basta un portátil normal: 8 GB de RAM (16 GB mejor), 20 GB libres y cualquier sistema operativo. No hace falta tarjeta gráfica: los modelos del curso están pensados para entrenar en CPU en minutos.

| Herramienta | Para qué | Versión de referencia |
|---|---|---|
| **Python** | el lenguaje del curso | 3.12 o 3.13 |
| **uv** | instala Python, crea el entorno virtual y gestiona dependencias | 0.9 o posterior |
| **JupyterLab** | cuadernos para explorar y experimentar | 4.x |
| **VS Code** (opcional) | editor con extensiones de Python y Jupyter | la última |
| **Git** | control de versiones del proyecto | 2.40 o posterior |
| **Docker** (algunos módulos) | bases de datos y servicios sin instalarlos | Docker Engine o Desktop 28 |

## Instalar uv y crear el proyecto

[uv](https://docs.astral.sh/uv/) sustituye a `pip`, `venv` y `pyenv` con una sola herramienta muy rápida. Se instala con una línea:

```bash
# Linux y macOS
curl -LsSf https://astral.sh/uv/install.sh | sh
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Crea el repositorio de BiciTuria y su entorno (solo la primera vez):

```bash
uv init bicituria --python 3.12     # crea la carpeta con pyproject.toml
cd bicituria
uv add jupyterlab pandas matplotlib seaborn scikit-learn
git init && echo -e "datos/\n.venv/\n.ipynb_checkpoints/\n.env" > .gitignore
```

Cada día, para trabajar:

```bash
cd bicituria
uv run jupyter lab                  # abre JupyterLab en el navegador con el entorno del proyecto
```

`uv run` activa el entorno virtual `.venv` por ti. Si un compañero clona tu repositorio, le basta `uv sync` para tener exactamente las mismas versiones, porque quedan apuntadas en `uv.lock`.

> [!TIP]
> **Desde cero.** Un **entorno virtual** es una carpeta con su propio Python y sus propias bibliotecas, separada del resto del sistema. Así un proyecto puede usar pandas 2 y otro pandas 3 sin pelearse. `uv` crea uno por proyecto en `.venv/`.

## Repaso exprés de Python

Si vienes de Java o JavaScript, esto es lo que más vas a usar:

```python
# listas, diccionarios y comprensiones
estaciones = [{"id": 1, "barrio": "Ruzafa", "capacidad": 20}, {"id": 2, "barrio": "Cabanyal", "capacidad": 15}]
grandes = [e["id"] for e in estaciones if e["capacidad"] >= 20]      # [1]
por_barrio = {e["barrio"]: e["capacidad"] for e in estaciones}      # {'Ruzafa': 20, 'Cabanyal': 15}

# funciones con valores por defecto y anotaciones de tipo
def ocupacion(bicis: int, capacidad: int = 20) -> float:
    return bicis / capacidad

# leer un CSV con pandas
import pandas as pd
viajes = pd.read_csv("datos/viajes.csv", parse_dates=["inicio", "fin"])
viajes.groupby(viajes["inicio"].dt.hour)["id"].count().plot(kind="bar")
```

Para un repaso más largo, el [tutorial oficial de Python en español](https://docs.python.org/es/3/tutorial/) es muy bueno.

## Asistentes de IA

En este curso estudias cómo funcionan los asistentes de IA, así que puedes usarlos, con dos condiciones: **declarar** en el `README.md` qué les has pedido y **entender** cada línea que entregas. Nunca pegues en un asistente externo datos personales reales: los de BiciTuria son sintéticos, los de una empresa no.

## Bibliotecas de este módulo

```bash
uv add jupyterlab pandas pyarrow numpy scipy matplotlib seaborn scikit-learn skrub pandera
```

| Biblioteca | Para qué la usas en este módulo |
|---|---|
| **pandas**, **pyarrow**, **NumPy** | leer, explorar y transformar las tablas de BiciTuria y guardarlas en Parquet (todas) |
| **matplotlib**, **seaborn** | histogramas, diagramas de caja, dispersión y mapas de calor (UD01 y UD02) |
| **SciPy** | estadística: asimetría, pruebas de hipótesis como chi cuadrado o Kolmogórov-Smirnov (UD02) |
| **skrub** | informe automático de una tabla con `TableReport` y codificación de categorías sucias (UD01, UD03 y UD04) |
| **pandera** | reglas de validación de un *DataFrame* que se comprueban solas (UD02 y UD03) |
| **scikit-learn** | imputación, escalado, codificación, canalizaciones y particiones (UD03 y UD04) |

Los datos son los de [BiciTuria](/guia/proyecto/) **con errores** (sin `--limpio`): en este módulo son la materia prima. Genera también una copia limpia en otra carpeta para comprobar al final cuántos errores has corregido:

```bash
uv run python bicituria.py --salida datos/bruto
uv run python bicituria.py --limpio --salida datos/referencia
```

> [!WARNING]
> La copia `datos/referencia` es solo para **evaluar** tu limpieza al final de cada práctica, nunca para limpiar copiando de ella: en un proyecto real no existe.
