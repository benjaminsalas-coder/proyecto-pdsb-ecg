# Ficha de Procedencia y Metadatos de la Señal Real

## 1. Identificación y Procedencia
* **Conjunto de datos original:** MIT-BIH Arrhythmia Database (versión 1.0.0, PhysioNet)[cite: 33].
* **Compilación utilizada:** *MIT-BIH Arrhythmia Database (Simple CSVs)*, versión 4 (actualización del 18/07/2025)[cite: 27].
* **Autores originales / Referencia científica:** Moody GB, Mark RG. *The impact of the MIT-BIH Arrhythmia Database*. IEEE Eng in Med and Biol 20(3):45-50 (May-June 2001). PMID: 11446209[cite: 27].
* **URL / Identificador persistente:**
  * Repositorio científico original: `https://physionet.org/content/mitdb/1.0.0/` (DOI: `10.13026/C2F305`).
  * Distribución tabular utilizada: Kaggle (`protobioengineering/mit-bih-arrhythmia-database-modern-2023` / Simple CSVs)[cite: 27].
* **Fecha de acceso:** Octubre de 2026[cite: 9].
* **Licencia y permisos:** Open Data Commons Attribution License v1.0 (ODC-By 1.0) en PhysioNet. Permite copiar, distribuir y analizar los datos citando la fuente original; los registros están completamente anonimizados (identificadores numéricos de sujeto).

## 2. Parámetros Técnicos y Metadatos del Registro Analizado
* **Identificador del registro:** `100` (sujeto anonimizado, grabación ambulatoria Holter de 2 canales)[cite: 27].
* **Archivos utilizados:** `100_ekg.csv` (señal continua), `100_annotations_1.csv` (marcas de referencia de cardiólogos) y `annotation_symbols.csv` (diccionario de símbolos)[cite: 27].
* **Tipo de señal:** Electrocardiograma (ECG) superficial continuo[cite: 16, 27].
* **Canales disponibles:** 2 derivaciones simultáneas (`MLII` como canal principal y `V5` como canal secundario)[cite: 27].
* **Unidades y escala:** Milivoltios ($\text{mV}$), digitalizados originalmente con resolución de 11 bits en un rango físico de $10\text{ mV}$ ($\pm 5\text{ mV}$)[cite: 26].
* **Frecuencia de muestreo ($f_s$):** $360\text{ Hz}$ (periodo de muestreo uniforme $T_s = 1/360\text{ s} \approx 2.778\text{ ms}$)[cite: 26, 27].
* **Cantidad de muestras y duración:** $650\,000$ muestras por canal, equivalentes a $1\,805.56\text{ segundos}$ ($30.09\text{ minutos}$) continuos.
* **Formato:** Texto plano separado por comas (`.csv`), codificación UTF-8, con columna de índice entero (`Unnamed: 0`), voltajes en punto flotante (`float64`) y anotaciones puntuales (`symbol`, 2 274 eventos marcados y 647 726 valores `NaN` en muestras sin evento).
* **Calidad de metadatos y limitaciones:** Metadatos completos y verificables. Como limitación, presenta ligera deriva de línea base por movimiento/respiración en tramos aislados y corresponde a un entorno clínico Holter de los años 1975–1979, por lo que no incluye la interferencia de red eléctrica de $50\text{ Hz}$ propia de un prototipo doméstico en Chile[cite: 26].

## 3. Justificación de Equivalencia y Proximidad con el Prototipo
* **Variable y fenómeno fisiológico:** Tanto el registro `100_ekg.csv` (`MLII`) como el prototipo futuro (sensor ECG superficial de un canal tipo AD8232 + microcontrolador) miden la misma variable física: diferencias de potencial eléctrico cardíaco superficial en $\text{mV}$ generadas por la despolarización y repolarización miocárdica[cite: 16].
* **Modalidad y configuración de electrodos:** La derivación modificada de extremidades `MLII` (electrodo negativo bajo clavícula derecha, positivo en quinto espacio intercostal izquierdo) es electrofisiológicamente equivalente a una derivación bipolár estándar de 3 electrodos ($\text{Ag/AgCl}$) empleada en sensores no invasivos de una derivación[cite: 16].
* **Compatibilidad espectral y temporal:** La frecuencia de muestreo de $360\text{ Hz}$ (Nyquist = $180\text{ Hz}$) cubre íntegramente el ancho de banda diagnóstico del ECG superficial ($0.05\text{–}100\text{ Hz}$) y es directamente replicable mediante el temporizador ADC de un microcontrolador comercial ($250\text{–}500\text{ Hz}$)[cite: 16, 23].
* **Diferencias que acotan el alcance:** El prototipo futuro presentará mayor susceptibilidad a artefactos de movimiento muscular y acople de red de $50\text{ Hz}$, además de requerir calibración de ganancia del ADC para expresar la salida en $\text{mV}$ absolutos antes de comparar amplitudes directamente[cite: 16, 33].