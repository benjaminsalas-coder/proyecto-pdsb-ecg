# Guía N.º 3 — Planificación, EDA e Ingeniería Inicial de Características

* **Responsable:** Estudiante (Modalidad individual).
* **Estado de planificación:** Ejes A, B y C documentados (`planificacion/` y `datos/`); EDA e ingeniería de características en desarrollo (`notebooks/`).
* **Procedencia y licencia de datos:** Registro continuo `100` de la *MIT-BIH Arrhythmia Database* ($f_s = 360\text{ Hz}$, derivaciones `MLII` y `V5`), distribuido bajo licencia abierta ODC-By 1.0. Ver detalles y recuperación en [`datos/README.md`](./datos/README.md) y [`datos/metadatos_fuente.md`](./datos/metadatos_fuente.md).

## Estructura de la Entrega
* `planificacion/`: `gantt.csv`, `gantt.pdf`, `materiales.csv`, `riesgos.md`.
* `datos/`: `README.md`, `metadatos_fuente.md`, `100_annotations_1.csv`, `annotation_symbols.csv`.
* `notebooks/`: `01_eda.ipynb`, `02_caracteristicas.ipynb`.
* `src/`: `procesamiento.py`.
* `figuras/`: Gráficos generados de forma reproducible.
* `informe/`: `informe_guia3.pdf`.
* `presentacion/`: `presentacion_guia3.pdf`.

## Instrucciones de Ejecución Reproducible
1. Ubicarse en la raíz del repositorio (`proyecto-pdsb/`).
2. Crear y activar el entorno virtual:
   ```powershell
   python -m venv .venv
   .venv\Scripts\activate
   python -m pip install -r requirements.txt