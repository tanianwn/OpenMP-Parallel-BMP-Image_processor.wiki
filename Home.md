Welcome to the OpenMP-Parallel-BMP-Image_processor wiki!

# Descripción

Este proyecto implementa procesamiento en paralelo de imágenes BMP utilizando **OpenMP**.  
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
- **OpenMP** para paralelizar la ejecución mediante *sections* y tareas.   
- **GCC** como compilador con soporte para `-fopenmp`.  
- Imágenes **BMP** como archivos de entrada y salida.
- Estructura de directorios:
bmp/
├── IMAGES/           # Imágenes de entrada
├── OUTIMAGES/        # Imágenes procesadas de salida
├── funciones.c       # Implementación de funciones y código principal
├── funciones.h       # Declaración de las funciones usadas
└── main.c            # Programa principal
---

## Elementos que garantizan los resultados esperados

- **Separación por modulós** de funciones, facilitando la reutilización y la claridad del flujo de procesamiento.  
- **Paralelización con OpenMP**, permitiendo ejecutar varias imágenes de manera simultánea y comparar rendimiento.  
- **Operaciones deterministas** en cada transformación, asegurando resultados idénticos imagen por imagen.  
- **Control del número de hilos**, permitiendo experimentación y medición del impacto en el desempeño.  
- **Procesamiento estandarizado de 30 imágenes**, lo que posibilita análisis consistentes en la fase de evaluación del rendimiento.

---

## Evidencia de la actividad

- Funcionamiento del programa.  
- Organización de directorios y archivos del proyecto.  
- Capturas de la salida generada por el programa.  
- Capturas del tiempos de ejecución.    
- Código en repositorio con documentación. 
