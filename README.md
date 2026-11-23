# Proyectos de Comunicaciones Digitales 📡

Repositorio dedicado a las prácticas, experimentos y análisis de procesamiento digital de señales y comunicaciones.

---

## 📌 Proyecto 1: Análisis Espectral de Notas Musicales con Phyphox

Este proyecto consiste en el análisis espectral de las notas musicales generadas por una lira (metalófono infantil) utilizando el micrófono de un teléfono inteligente y la aplicación **Phyphox**.

### 📝 Descripción
El objetivo principal es determinar experimentalmente la frecuencia fundamental de cada nota musical mediante la **Transformada Rápida de Fourier (FFT)** y comparar los resultados obtenidos con las frecuencias teóricas correspondientes a la escala musical temperada. Además, se evalúa el impacto de la resolución espectral sobre la precisión de las mediciones comparando tres tamaños de FFT: **2048, 8192 y 32768 muestras**.

### 📂 Contenido de este Proyecto en el Repositorio
* `CODIGO matlab.zip` — Scripts en MATLAB (`readtable`, `max`, `plot`) para lectura de CSV, detección de picos y graficación.
* `CODIGO python.zip` — Scripts en Python (`pandas`, `numpy`, `matplotlib`, `scipy.signal.find_peaks`) para el procesamiento numérico y espectral.
* `descripcion del experimento...` — Documento detallado con el marco teórico, metodología y tablas comparativas.
* `link___VIDEO EXPERIMENTO...` — Enlace a la demostración práctica del experimento.

### 🛠️ Tecnologías y Hardware
* **Adquisición de datos:** App Phyphox (módulo *Audio Spectrum*) en un Redmi Note 13 Pro (micrófono MEMS integrado).
* **Procesamiento:** Python y MATLAB.

### 📊 Conclusiones Principales
* **FFT de 2048 muestras:** Respuesta rápida en tiempo real y bajo consumo computacional, pero menor resolución espectral y mayor margen de error.
* **FFT de 8192 muestras:** Equilibrio óptimo entre velocidad de procesamiento y claridad para identificar la frecuencia fundamental.
* **FFT de 32768 muestras:** Máxima resolución espectral y precisión en la frecuencia medida (errores de hasta 0.015%), facilitando la detección de armónicos a costa de un mayor tiempo de adquisición.
