## Descripción de la actividad

El objetivo de esta actividad es **diseñar filtros digitales pasa bajos, pasa altos y pasa bandas** utilizando Python. Se analizan señales antes y después de aplicar los filtros para evaluar su efectividad en la eliminación de ruido o selección de frecuencias específicas.

Se aplican conceptos clave como:

- Diseño de filtros digitales (pasa bajos, pasa altos, pasa banda)
- Respuesta en frecuencia de un filtro
- Aplicación de filtros a señales con ruido

Se utilizan librerías de Python como **NumPy**, **SciPy** y **Matplotlib** para generar, procesar y visualizar las señales.

---

## Señal de entrada

- Se generó una señal compuesta por varias frecuencias: **5 Hz, 50 Hz y 120 Hz**.  
- Se agregó **ruido blanco** para simular un escenario real.  
- La señal resultante se grafica para observar cómo luce antes del filtrado.

---

## Diseño de filtros

Se implementaron filtros **Butterworth** de los siguientes tipos:

1. **Pasa Bajos (Low-pass)**  
   - Deja pasar únicamente frecuencias bajas (menores a 20 Hz).  
   - Atenúa las frecuencias altas, eliminando ruido y componentes no deseadas.  

2. **Pasa Altos (High-pass)**  
   - Deja pasar únicamente frecuencias altas (mayores a 40 Hz).  
   - Atenúa las frecuencias bajas, eliminando componentes lentas o de baja frecuencia.  

3. **Pasa Banda (Band-pass)**  
   - Permite solo un rango específico de frecuencias (20–60 Hz).  
   - Bloquea tanto frecuencias bajas como altas fuera de la banda.

---

## Aplicación del filtrado

- Se diseñó cada filtro con la función `butter()` de **SciPy**.  
- Cada filtro se aplicó a la señal con `lfilter()`.  
- Se compararon las señales **antes y después del filtrado** mediante gráficas.  
- Se verificó la efectividad del filtro observando cómo cada componente de frecuencia se atenúa o se mantiene.

---

## Respuesta en frecuencia

- Se analizó la **respuesta en frecuencia** de cada filtro usando `freqz()`.  
- Esto permite visualizar cómo el filtro afecta a diferentes frecuencias y garantiza que cumpla con el diseño esperado.

---

## Resultados

- **Filtro pasa bajos**: Conserva la señal de 5 Hz y elimina componentes de 50 y 120 Hz.  
- **Filtro pasa altos**: Conserva las frecuencias de 50 y 120 Hz y elimina la de 5 Hz.  
- **Filtro pasa banda**: Permite solo frecuencias entre 20 y 60 Hz, eliminando todo lo demás.  

Las gráficas muestran claramente cómo cada filtro modifica la señal y reducen el ruido de manera efectiva.

---

## Conclusión

Esta actividad permitió comprender cómo diseñar filtros digitales y evaluar su comportamiento sobre señales reales con ruido. Además, se aprendió a:

- Generar señales compuestas y agregar ruido simulado
- Diseñar filtros Butterworth para distintos fines
- Analizar resultados con gráficas y respuesta en frecuencia  

El uso de Python facilita la experimentación y comparación de filtros de manera rápida y visual.

---

## Requisitos

- Python 3.x  
- Librerías: `numpy`, `scipy`, `matplotlib`  
- Para instalar las librerías:  
  ```bash
  pip install numpy scipy matplotlib
