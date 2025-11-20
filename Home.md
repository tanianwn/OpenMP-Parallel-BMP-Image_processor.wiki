Welcome to the OpenMP-Parallel-BMP-Image_processor wiki!

# Descripción

Este proyecto implementa procesamiento en paralelo de imágenes BMP utilizando **OpenMP**.  
El objetivo principal es acelerar el procesamiento de un conjunto de imágenes grandes aplicando distintas transformaciones:

- Conversión a escala de grises  
- Inversión vertical  
- Inversión horizontal  
- Aplicación de un filtro *blur* con kernel grande  

Cada transformación está encapsulada en funciones separadas, y el procesamiento de las imágenes se paraleliza mediante **sections** para distribuir la carga entre múltiples hilos

---

# Marco Teórico

### ¿Qué es una imagen de gran formato? 

Una imagen de gran formato es un archivo digital con una resolución significativamente alta, esto significa un gran cantidad de píxeles que deben ser procesados de manera individual. Este tipo de imágenes requiere más memoria, mayor ancho de banda y un tiempo de procesamiento considerable debido al volumen de datos que contienen. En el contexto de este proyecto, trabajar con imágenes de gran formato resulta especialmente relevante porque amplifica el costo computacional de operaciones como el desenfoque. 

### ¿Cómo funcionan las librerías con respecto a malloc?

En C, cuando una librería o una función necesita trabajar con datos cuyo tamaño no se conoce en tiempo de compilación (como una imagen, un grafo, un buffer, etc.), utiliza ```malloc()``` para reservar memoria dinámica en el heap. En este caso las funciones reciben o generan un puntero que apunta a ese bloque de memoria, lo usan internamente para almacenar los datos que procesan y luego lo devuelven o lo modifican.

Las funciones, piden a ```malloc()``` un espacio del tamaño requerido y operan sobre él. Una vez que la función termina su trabajo, el programa principal, o la librería, debe liberar ese espacio con free(), porque malloc() nunca libera memoria automáticamente.

---

## Herramientas empleadas

Las herramientas empleadas incluyen: 

- Lenguaje **C** como base del desarrollo.  
- **OpenMP** para paralelizar la ejecución mediante *sections* y tareas.   
- **GCC** como compilador con soporte para `-fopenmp`  
- Imágenes **BMP** como archivos de entrada y salida

---

## Elementos que garantizan los resultados esperados

- **Separación por modulós** de funciones, facilitando la reutilización y la claridad del flujo de procesamiento  
- **Paralelización con OpenMP**, permitiendo ejecutar varias imágenes de manera simultánea y comparar rendimiento  
- **Operaciones deterministas** en cada transformación, asegurando resultados idénticos imagen por imagen
- **Control del número de hilos**, permitiendo experimentación y medición del impacto en el desempeño
- **Procesamiento estandarizado de 30 imágenes**, lo que posibilita análisis consistentes en la fase de evaluación del rendimiento

---

## Evidencia de la actividad

- Funcionamiento del programa
- Organización de directorios y archivos del proyecto
- Capturas de la salida generada por el programa
- Capturas del tiempo de ejecución total
- Código en repositorio con documentación

---
## Estructura de directorios:

bmp/

├─ BMPIMAGES/           
├─ OUTIMAGES/        
├─ funciones.c       
├─ funciones.h       
└─ main.c
