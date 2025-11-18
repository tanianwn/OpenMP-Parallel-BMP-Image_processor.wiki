Welcome to the OpenMP-Parallel-BMP-Image_processor wiki!

# Descripción

Este proyecto implementa un procesador paralelo de imágenes BMP utilizando **OpenMP**.  
El objetivo principal es acelerar el procesamiento de un conjunto de imágenes grandes aplicando distintas transformaciones:

- Conversión a escala de grises  
- Inversión vertical  
- Inversión horizontal  
- Aplicación de un filtro *blur* con kernel grande  

Cada transformación está encapsulada en funciones separadas, y el procesamiento de las imágenes se paraleliza mediante **sections** para distribuir la carga entre múltiples hilos.

---

## Herramientas empleadas

Las herramientas empleadas incluyen: 

- Lenguaje **C** como base del desarrollo.  
- **OpenMP** para paralelizar la ejecución mediante *sections* y/o tareas.  
- **Makefile** para automatizar la compilación.  
- **GCC** como compilador con soporte para `-fopenmp`.  
- Imágenes **BMP** como archivos de entrada y salida.

---

## Elementos que garantizan los resultados esperados

- **Separación modular** de funciones, facilitando la reutilización y la claridad del flujo de procesamiento.  
- **Paralelización explícita con OpenMP**, permitiendo ejecutar varias imágenes de manera simultánea y comparar rendimiento.  
- **Operaciones deterministas** en cada transformación, asegurando resultados idénticos imagen por imagen.  
- **Control del número de hilos**, permitiendo experimentación y medición del impacto en el desempeño.  
- **Procesamiento estandarizado de 30 imágenes**, lo que posibilita análisis consistentes en la fase de evaluación del rendimiento.

---

## Evidencia de la actividad

- Funcionamiento del programa.  
- Organización de directorios y archivos del proyecto.  
- Capturas del código.  
- Capturas de la salida generada por el programa.  
- Capturas de los tiempos de ejecución.  
- Gráficas de comparación de tiempo secuencial vs. paralelo.  
- Código en repositorio con documentación.
