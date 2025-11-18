# Metodología

---

### Diseño de la Solución Propuesta

#### **Objetivo**

La solución fue diseñada con el objetivo de **procesar imágenes BMP** mediante técnicas de **paralelización usando OpenMP**, optimizando el tiempo de ejecución al distribuir el trabajo entre **múltiples hilos**.

El sistema permite:
* **Cargar** imágenes.
* **Aplicar transformaciones específicas** (como inversión de color, escala de grises o filtros básicos).
* **Comparar los tiempos de ejecución** **serial vs. paralelo**, evaluando el impacto de la paralelización en el rendimiento.

---

### Metodología Utilizada

La metodología utilizada para este proyecto fue la siguiente:

#### **Preparación del entorno de trabajo**

1.  **Configuración de Desarrollo:** Se configuró un entorno de desarrollo en **C** con soporte para **OpenMP**.
2.  **Verificación del Compilador:** Se verificó que el compilador utilizado (como **gcc**) estuviera correctamente instalado y tuviera soporte para la bandera de compilación `-fopenmp`.
3.  **Estructura de Carpetas:** Se preparó una estructura de carpetas para manejar los siguientes componentes:
    * **Código fuente** (`.c`, `.h`)
    * **Imágenes de entrada** en formato **BMP**
    * **Imágenes procesadas de salida**
    * **Scripts** de compilación y pruebas
### Lectura y Validación de Imágenes BMP

Se implementó una función encargada de abrir archivos **.bmp**, leer sus cabeceras y realizar las siguientes validaciones clave:

* **Tamaño del archivo**
* **Dimensiones** (ancho y alto)
* **Profundidad de color**

Una vez validados, los datos de la imagen se almacenaron en una **estructura manejable** para facilitar el procesamiento paralelo.

---

### Diseño de Funciones de Procesamiento

Se desarrollaron funciones modulares para aplicar las transformaciones deseadas a la imagen.

* **División de Tareas:** Cada función se dividió en **bloques paralelizables**, operando principalmente sobre:
    * Arreglos de píxeles
    * Secciones independientes de la imagen
* **Seguridad:** El diseño asegura la **ausencia de *race conditions***, ya que cada hilo trabaja en **regiones de datos separadas** e independientes.

---

### Paralelización con OpenMP

Se utilizaron directivas de OpenMP para la distribución eficiente del trabajo:

* Se añadieron directivas OpenMP (`#pragma omp parallel for`) para distribuir el trabajo entre los hilos del sistema.
* Se determinó qué secciones debían paralelizarse basándose en:
    * **Independencia de datos**
    * **Tamaño del trabajo** (para que la ganancia supere al *overhead*)
    * **Minimización de *overhead*** (costo de crear y sincronizar hilos)

---

### Control y Medición del Tiempo

Para la evaluación del rendimiento, se diseñó un sistema de medición robusto:

* **Medición:** Se utilizó la función `omp_get_wtime()` para medir el tiempo de ejecución paralelo.
* **Comparación:** Se realizaron comparativos con ejecuciones seriales equivalentes para obtener una base de referencia.
* **Métricas:** Finalmente, se calculó el **speedup**, el **tiempo total** y la **eficiencia** obtenida gracias a la paralelización.

---

### Generación y Almacenamiento de Resultados

El proceso de finalización incluyó la gestión de *outputs* y la verificación de datos:

* Las imágenes resultantes se guardaron en la carpeta correspondiente en formato **BMP**.
* Los tiempos obtenidos se **registraron** para su análisis posterior.
* Se verificó manualmente que cada imagen procesada mantuviera su **integridad** visual y estructural.

---
## Entradas y Salidas

---

### Entradas

Las entradas necesarias para la ejecución del sistema provienen de dos fuentes principales: los archivos de procesamiento y los parámetros definidos por el usuario.

* **Archivos de Imagen BMP:**
    * Ubicados en la **carpeta de entrada** (input) designada.
* **Parámetros Seleccionados por el Usuario:**
    * **Tipo de procesamiento:** Define la operación a aplicar (e.g., filtro, inversión de color, escala de grises, u otra transformación).
    * **Número de hilos:** Especifica cuántos hilos utilizará OpenMP para la ejecución paralela.

---

### Salidas

Los resultados del sistema se presentan en forma de archivos procesados y métricas de rendimiento detalladas.

* **Archivos de Imagen Generados:**
    * Archivos **BMP** resultantes del procesamiento paralelo, guardados en la carpeta de salida.
* **Métricas de Rendimiento:**
    * **Tiempos de ejecución** obtenidos para la **Versión serial**.
    * **Tiempos de ejecución** obtenidos para la **Versión paralela**.
    * **Comparación de rendimiento** de ambos enfoques (incluyendo métricas como el *speedup* y la eficiencia).

## Condiciones de Operación del Experimento

---

Las siguientes condiciones son necesarias para la correcta ejecución y evaluación del experimento:

### Requisitos del Entorno

1.  **Compilador Compatible:** Contar con un compilador que soporte la especificación OpenMP, como **gcc** o **clang**.
2.  **Sistema Operativo:** Ejecutar el programa en un sistema operativo que soporte **multiprocesamiento** (se recomienda **Linux** o **macOS**).
3.  **Hardware:** El sistema debe disponer de **múltiples núcleos** (CPU cores) para poder observar y medir mejoras significativas en el tiempo de ejecución gracias a la paralelización.

### Requisitos del Archivo de Entrada

* **Formato de Imagen:** Las imágenes de entrada deben estar estrictamente en formato **BMP descomprimido** (específicamente, de **24 bits** de profundidad de color).

### Procedimiento en Terminal

Se requiere acceso a la terminal para los siguientes pasos:

* **Compilación del Proyecto con OpenMP:**
    ```bash
    gcc -fopenmp main.c funciones.c -o image_processor
    ```
* **Ejecución del Programa:**
    ```bash
    ./image_processor imagen.bmp salida.bmp
    ```
* El sistema debe disponer de múltiples núcleos para observar mejoras en tiempo.

* El experimento debe repetirse varias veces para obtener tiempos consistentes.


## Especificaciones del Sistema

---
* **Lenguaje de Programación:** **C**
* **Paralelización:** **OpenMP** (Open Multi-Processing)
* **Formatos Soportados:** **BMP 24 bits** (formato descomprimido)

### Requisitos de Hardware y Software

| Categoría | Especificación |
| :--- | :--- |
| **Sistema Operativo** | Recomendado: **Linux** (ej. Ubuntu), **macOS** o **Windows** con entorno de desarrollo como MSYS2/MinGW. |
| **Arquitectura** | **CPU multinúcleo** (multicore), esencial para la paralelización. |
| **Compilador** | **GCC** (GNU Compiler Collection) con soporte para la bandera de compilación `-fopenmp`. |

### Librerías Utilizadas

El proyecto requiere la inclusión de las siguientes librerías:

* **OpenMP** (para la gestión de hilos y paralelización).
* **Librerías estándar de C:**
    * `stdio.h` (manejo de entrada/salida)
    * `stdlib.h` (utilidades generales, asignación de memoria)
    * `string.h` (manejo de cadenas y *buffers* de memoria)

### Especificaciones del Sistema
 
- **Lenguaje de programación:** C
- **Paralelización:** OpenMP
- **Sistema Operativo recomendado:** Linux (Ubuntu), macOS o Windows con MSYS2/MinGW
- **Arquitectura recomendada:** CPU multinúcleo
- **Formatos soportados:** BMP 24 bits
- **Compilador:** GCC con soporte para -fopenmp
- **Librerías utilizadas:**
   - OpenMP
   - Librerías estándar de C (stdio.h, stdlib.h, string.h)