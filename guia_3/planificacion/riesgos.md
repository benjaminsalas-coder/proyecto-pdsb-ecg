# Planificación: Hitos, Ruta Crítica y Gestión de Riesgos

**Horizonte temporal:** Periodos relativos `S1` a `S10` (correspondientes a las 10 sesiones de trabajo restantes dentro del ciclo de 12 clases del curso, ubicándose la entrega de la Guía N.º 3 en `S3` / Hito 3).

---

## 1. Tabla de Hitos Verificables

| ID Hito | Tarea Asociada | Criterio de Aceptación | Responsable | Periodo Previsto | Estado | Evidencia Verificable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **H1** | T1 | Problema técnico, objetivos observables y vínculo con prototipo redactados sin afirmaciones clínicas. | Estudiante (Individual) | S2 | Completado | `README.md` y Sección 2 del informe |
| **H3** | T3 | Registro continuo MIT-BIH (`100_ekg.csv`) descargado con $f_s = 360\text{ Hz}$ y metadatos verificados. | Estudiante (Individual) | S3 | Completado | `guia-3/datos/metadatos_fuente.md` |
| **H4** | T4 | DataFrame cargado sin alterar el original, con diccionario de datos, control `1.5*IQR` y figuras. | Estudiante (Individual) | S3 | Completado | `guia-3/notebooks/01_eda.ipynb` |
| **H6** | T6 | Al menos 2 características cuantitativas (temporal y espectral) calculadas por ventana y prueba sintética validada. | Estudiante (Individual) | S3 | Pendiente | `guia-3/notebooks/02_caracteristicas.ipynb` |
| **H7** | T7 | Repositorio clonable desde cero, informe PDF (4-6 págs.), presentación y video publicados en GitHub. | Estudiante (Individual) | S3 | Pendiente | Enlace único de repositorio en GitHub |
| **H9** | T9 | Algoritmo de detección de picos R operativo sobre registro continuo con contraste frente a anotaciones médicas. | Estudiante (Individual) | S7 | Pendiente | Módulo `src/` y tabla de validación |
| **H10** | T10 | Sensor ECG no invasivo adquirido y registro piloto propio capturado con protocolo seguro. | Estudiante (Individual) | S8 | Pendiente | `materiales.csv` actualizado y señal piloto |
| **H12** | T12 | Pipeline integrado validado en datos públicos y propios, documentado en informe y defensa final. | Estudiante (Individual) | S10 | Pendiente | Informe final PDF y presentación |

---

## 2. Dependencias, Holguras, Ruta Crítica y Mecanismo de Seguimiento

* **Dependencias principales:** El flujo computacional es estrictamente secuencial en su base metodológica: `T1 -> T3 -> T4 -> T5 -> T6 -> T8 -> T9 -> T11 -> T12`. No es técnicamente válido extraer características espectrales (`T6`) ni diseñar filtros (`T8`) sin haber auditado previamente la frecuencia de muestreo y la calidad de la serie temporal (`T4` y `T5`). En paralelo, la gestión de hardware (`T10`) depende únicamente de la definición de requisitos y datos (`T3`), ejecutándose en una rama concurrente.
* **Ruta crítica:** Está conformada por la cadena **`T1 -> T3 -> T4 -> T5 -> T6 -> T8 -> T9 -> T11 -> T12`**. Cualquier retraso en la validación de características (`T6`), el filtrado digital (`T8`) o la detección de complejos QRS (`T9`) desplaza directamente la integración (`T11`) y el cierre del curso (`T12`), ya que estas tareas tienen **holgura cero**.
* **Holguras disponibles:** La actividad **`T10` (Definición de hardware y adquisición piloto)** cuenta con una ventana de 4 periodos (`S5` a `S8`) en paralelo al desarrollo algorítmico, disponiendo de **2 periodos de holgura** antes de bloquear la integración en `T11`.
* **Mecanismo de actualización del avance (`%`):** El porcentaje de avance no se calcula por tiempo transcurrido, sino mediante hitos binarios y entregables verificables en Git: `0 %` (tarea no iniciada), `25 %` (estructura de código/documento creada), `50 %` (ejecución preliminar con datos reales), `75 %` (validación y contraste completados) y `100 %` (archivo versionado con `git commit` y verificado en ejecución limpia).

---

## 3. Análisis de Riesgos y Contingencias

| ID Riesgo | Descripción del Riesgo | Probabilidad | Impacto | Señal Temprana | Responsable | Respuesta Alternativa / Contingencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | **Retraso o falta de disponibilidad de hardware** (sensor ECG AD8232, electrodos o microcontrolador) o falta de presupuesto para compra. | Media | Alto | Falta de stock local o tiempos de envío superiores a `S6` durante la cotización en `T10`. | Estudiante (Individual) | Activar la modalidad 100 % basada en datos públicos utilizando registros adicionales de PhysioNet/MIT-BIH con distintas patologías (`119`, `200`, `201`) para validar la generalización del algoritmo sin comprometer el alcance del curso. |
| **R2** | **Contaminación severa por ruido o artefactos de movimiento** en registros propios piloto (interferencia de red de $50\text{ Hz}$ en Chile o pérdida de contacto de electrodos). | Alta | Medio | Saturación de amplitud (*clipping*), deriva de línea base superior a $\pm 2\text{ mV}$ o imposibilidad de distinguir complejos QRS en `T10`. | Estudiante (Individual) | Aplicar acondicionamiento digital en `T8` (filtro pasa-banda $0.5\text{–}40\text{ Hz}$ y filtro *notch* de $50\text{ Hz}$), descartar segmentos saturados bajo criterios explícitos y usar registros MIT-BIH como referencia limpia. |
| **R3** | **Pérdida de información morfológica por submuestreo inadecuado** o aliasing al reducir la tasa de muestreo para pruebas de eficiencia computacional. | Baja | Medio | Atenuación visible de la amplitud del pico R o aparición de componentes espurias en el espectro PSD durante `T5` y `T6`. | Estudiante (Individual) | Mantener la tasa nativa de $360\text{ Hz}$ para el análisis principal y utilizar exclusivamente remuestreo con filtro antialiasing FIR (`scipy.signal.resample_poly`) cuando se requiera reducir frecuencia. |
| **R4** | **Restricciones éticas, de privacidad o tamaño de archivo al publicar en GitHub** (intento de subir archivos `.csv` de gran volumen o registros personales sin anonimizar). | Baja | Alto | Advertencias de tamaño de GitHub ($> 50\text{ MB}$ / $100\text{ MB}$) o presencia de datos locales sin filtrar en `git status`. | Estudiante (Individual) | Excluir datos pesados o sensibles mediante `.gitignore` (`datos_locales/`), versionar únicamente muestras autorizadas, metadatos (`metadatos_fuente.md`) e instrucciones de descarga reproducible. |