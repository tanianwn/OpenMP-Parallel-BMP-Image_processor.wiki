### Características del equipo

| Característica        | Detalle                                   |
|-----------------------|--------------------------------------------|
| Modelo                | HP EliteBook 1040 G4                       |
| Procesador            | Intel® Core™ i7-7600U × 4 (2 núcleos / 4 hilos) |
| Memoria RAM           | 16.0 GiB                                   |
| Disco                 | 512.1 GB SSD                               |
| Gráficos              | Intel® HD Graphics 620                     |
| Sistema Operativo     | Ubuntu 24.04.3 LTS                         |
| Kernel                | Linux 6.14.0-35-generic                    |
| GNOME                 | Versión 46                                 |
| Firmware              | P96 Ver. 01.34                             |
| Arquitectura          | 64 bits                                    |


### Comparación de resultados esperados vs. obtenidos

El comportamiento esperado del sistema era que la versión paralelizada con OpenMP **redujera notablemente el tiempo de procesamiento** al aumentar el número de hilos.  
Sin embargo, durante las pruebas ocurrió lo siguiente:

## Tiempos de ejecución según número de hilos

| Número de hilos | Tiempo de ejecución (segundos) |
|-----------------|--------------------------------|
| 30 hilos        | 5656.60 s                      |
| 100 hilos       | 5600.65 s                      |
| 1000 hilos      | 5735.45 s                      |


- Con **30 hilos**, el tiempo de ejecución fue aproximadamente **5656.60 segundos**.  
- Al aumentar a **100 hilos**, el tiempo se mantuvo prácticamente igual.  
- Incluso con **1000 hilos**, el tiempo seguía sin variaciones significativas.

Estos resultados sugieren o se infiere que el procesador utilizado (un **Intel**) no está aprovechando de manera óptima un número muy elevado de hilos para este tipo de tarea. Esto quiere decir que el paralelismo no se ejecuta de buena manera en este procesador, sin embargo, **las 30 imágenes fueron procesadas correctamente**, y la funcionalidad del sistema se conserva.

Se espera que, con un procesador más orientado a la paralelización (por ejemplo, **AMD Ryzen con mayor número de núcleos reales**), el rendimiento mejore y la escalabilidad sea más evidente.

Por el otro lado, se observó que el tiempo de ejecución **incrementa notablemente** al llegar al procesamiento de ```color_blur```.  
Esto se debe a que esta operación requiere:

- **Más accesos a memoria**, ya que cada píxel necesita leer varios valores vecinos.  
- **Mayor carga computacional**, al aplicar un filtro que combina múltiples valores por píxel.  
- **Sincronización adicional entre hilos**, lo que introduce esperas y reduce el paralelismo efectivo.

En conjunto, estos factores hacen que ```color_blur``` **sea la etapa más costosa del programa**. 


**Ejemplo con reusultado obtenido**  

![WhatsApp Image 2025-11-18 at 17 40 05](https://github.com/user-attachments/assets/2c1524a3-69a2-42f9-89c1-4c6949b02666)
<p align="center"><em>Figura 1. Ejemplo de la salida en terminal de una ejecución con 30 hilos.</em></p>

![WhatsApp Image 2025-11-18 at 18 15 01](https://github.com/user-attachments/assets/92802f1e-6969-48da-820b-12d86e63531e)
<p align="center"><em>Figura 2. Imagen resultante del procesamiento con <code>color_blur</code>.</em></p>

![WhatsApp Image 2025-11-18 at 18 14 33](https://github.com/user-attachments/assets/aa539675-5dd7-49d5-baec-808233e6cf3a)
<p align="center"><em>Figura 3. Imagen convertida a escala de grises con <code>to_gray()</code>.</em></p>

![WhatsApp Image 2025-11-18 at 18 13 13](https://github.com/user-attachments/assets/a6eef18d-f58e-453e-b71d-02872419cfd8)
<p align="center"><em>Figura 4. Imagen invertida verticalmente usando <code>invert_vertical()</code>.</em></p>


![WhatsApp Image 2025-11-18 at 18 12 24](https://github.com/user-attachments/assets/ebeb986a-0e0e-4458-993d-fc6da0bfea7b)
<p align="center"><em>Figura 5. Resultado del procesamiento con <code>inv_ing()</code>.</em></p>

 
> **imagenes convertidas a JPEG con fines demostrativos**
---
## Limitaciones de las pruebas realizadas

Cabe aclarar que los resultados obtenidos,en cuanto a tiempo, no representan una comparación óptima del rendimiento, ya que el procesador no ejecutó el paralelismo de la forma esperada y esto afectó directamente los tiempos registrados. Además, la cantidad de pruebas realizadas fue limitada debido a las restricciones de tiempo y recursos disponibles, por lo que no se generó un conjunto más amplio de mediciones que permitiera un análisis más robusto.

---
### Errores de medición y calibración
Durante el análisis se identificaron varias fuentes de error que pueden afectar los resultados:

- Variaciones en la **carga del sistema** durante las pruebas.  
- Diferencias entre el número de hilos solicitados y los que el sistema realmente asigna.  
- **Overhead de gestión de hilos** cuando la imagen es pequeña.  
- Tiempo de **lectura/escritura del archivo BMP**, que puede influir si no se separa del tiempo de procesamiento interno.

**Medidas aplicadas para mejorar la precisión:**

- Promediar múltiples ejecuciones.  
- Ejecutar las pruebas en un entorno con **baja actividad del sistema**.  
- Ajustar el número de hilos al **tamaño real de la carga** y a la arquitectura del CPU.


---

### Condiciones del experimento
Las pruebas se realizan bajo las siguientes condiciones:

- CPU multinúcleo con soporte para paralelización.  
- Imágenes BMP con resolución mayor a 2000 pixeles en largo y ancho.  
- Mismo tipo de procesamiento aplicado en todas las ejecuciones.  
- Tiempo medido exclusivamente con `omp_get_wtime()`.  
- Mínimo de **5 pruebas por configuración** (número de hilos) para obtener valores consistentes.

