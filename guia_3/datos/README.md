# Datos de Referencia — Guía N.º 3

* **Origen:** *MIT-BIH Arrhythmia Database (Simple CSVs)*, registro `100` ($f_s = 360\text{ Hz}$, derivaciones `MLII` y `V5`)[cite: 27].
* **Licencia:** Open Data Commons Attribution License v1.0 (ODC-By 1.0) — uso académico y científico autorizado con atribución.
* **Archivos incluidos / requeridos:**
  * `100_ekg.csv`: Serie temporal continua de $650\,000$ muestras (`MLII`, `V5`, `symbol`)[cite: 27].
  * `100_annotations_1.csv`: Índices de muestra y clasificación de referencia de los $2\,274$ eventos anotados[cite: 27, 29].
  * `annotation_symbols.csv`: Diccionario de símbolos clínicos del estándar PhysioNet[cite: 27].
* **Instrucciones de recuperación:** Si el archivo `100_ekg.csv` no está presente localmente, descárguelo desde el conjunto *MIT-BIH Arrhythmia Database (Simple CSVs)* en Kaggle o PhysioNet (`mitdb/1.0.0`, registro `100`) y ubíquelo en `guia-3/datos/` (o `datos_locales/`) antes de ejecutar los cuadernos[cite: 16, 18, 27].