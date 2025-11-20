---

# Diseño de la Solución Propuesta

## **Objetivo**

La solución fue diseñada con el objetivo de procesar imágenes BMP mediante técnicas de **paralelización usando OpenMP**, optimizando el tiempo de ejecución al distribuir el trabajo entre **múltiples hilos**.

El sistema permite cargar imágenes, aplicar transformaciones específicas (como inversión de color, escala de grises, etc) y analizar el tiempo de ejecución en paralelo, evaluando el impacto de la paralelización en el rendimiento.

---
## Metodología Utilizada

La metodología utilizada para este proyecto fue la siguiente:

#### **Preparación del entorno de trabajo**

1.  Se configuró un entorno de desarrollo en **C** con soporte para **OpenMP**.
2.  Se verificó que el compilador utilizado (**gcc**) estuviera correctamente instalado y tuviera soporte para la bandera de compilación `-fopenmp`.
3.  Se preparó una estructura de carpetas para manejar los siguientes componentes:
    * **Código fuente** (`.c`, `.h`)
    * **Imágenes de entrada** en formato **BMP**
    * **Imágenes procesadas de salida**
    * **Scripts** de compilación y pruebas

### Lectura y Validación de Imágenes BMP

Se implementó una función encargada de abrir archivos **.bmp**, leer sus cabeceras y realizar las funciones correspondientes.
Se almacenaron los datos de la imagen en una estructura manejable para el procesamiento paralelo.

---

### Diseño de Funciones de Procesamiento

* Se desarrollaron funciones para aplicar las transformaciones deseadas a la imagen.

* Cada función se dividió en **bloques paralelizables**, operando principalmente sobre:
    * Arreglos de píxeles
    * Secciones independientes de la imagen
* El diseño asegura la ausencia de **race conditions**, ya que cada hilo trabaja en **regiones de datos separadas** e independientes.

---

### Paralelización con OpenMP

* Se utilizaron directivas de OpenMP (`#pragma omp parallel for`) para distribuír los trabajos en los hlos

* Se determinó qué secciones debían paralelizarse basándose en:
    * Independencia de datos
    * Tamaño del trabajo
    * Costo de crear y sincronizar hilos)

### Paralelismo a nivel de tareas y no de datos

Se elige el **paralelismo a nivel de tareas** mediante `sections` ya que:

* El programa procesa **muchas imágenes diferentes al mismo tiempo**, lo que implica un procesamiento mayor. 
* Cada **imagen completa constituye una tarea independiente**.
* Cada imagen pasa por su propia secuencia de procesamiento (funciones: `inv_ing`, `to_gray`, `invert_vertical`, `color_blur`).

###  Beneficios de este enfoque

Esto permite:

1.  Procesar cada imagen de forma **completamente independiente**.
2.  Ejecutar muchas imágenes en **paralelo sin depender** entre ellas.
3.  Mantener dentro de cada tarea (el procesamiento de una imagen), el **paralelismo a nivel de datos** en los bucles internos de las funciones individuales (mediante `parallel for`).


### Partes críticas de la paralelización

Las partes donde se aplica la paralelización se muestran en cada función, dentro de sus bucles internos, mediante directivas como:

- `#pragma omp parallel for`
- `#pragma omp parallel for collapse(2)`

Y a nivel de tareas en el archivo principal:

- `#pragma omp parallel`
- `#pragma omp sections`
- `#pragma omp section`


---
## Hilos de Ejecución 

El número de hilos se determina de acuerdo con la configuración indicada en el programa; en este caso, se utiliza ```omp_set_num_threads()``` para establecer cuántos hilos se desean crear. Se realizan pruebas con diferentes cantidades de hilos para **determinar cuál configuración ofrece el mejor rendimiento**. 

Hablando de un ámbito general el número real de hilos de ejecución también depende de las capacidades del procesador: 
**Cuántos núcleos físicos tiene y cuántos hilos por hardware puede manejar.** 

Si se solicitan más hilos de los que el CPU soporta, OpenMP los crea, pero no se obtiene mayor velocidad porque los hilos “compiten” por el mismo recurso. El número de hilos depende tanto de lo que se especifique en código como del tamaño y capacidad del CPU.

---

### Control y Medición del Tiempo

Se diseñó un sistema de medición usando:

* `omp_get_wtime()` para medir el tiempo de ejecución paralelo.

---

### Generación y Almacenamiento de Resultados

* Las imágenes resultantes se guardaron en la carpeta correspondiente en formato **BMP**.
* Los tiempos obtenidos se **registraron** para su análisis posterior.
* Se verificó manualmente que cada imagen procesada mantuviera su **integridad** visual 

---

## Entradas y Salidas

---

### Entradas

Las entradas necesarias para la ejecución del sistema provienen de dos fuentes principales: los archivos de procesamiento y los parámetros definidos

* **Archivos de Imagen BMP:** Ubicados en la **carpeta de entrada** designada.
* **Tipo de procesamiento:** Define la operación a aplicar (e.g., filtro, inversión de color, escala de grises, etc).
* **Número de hilos:** Se especifica cuántos hilos utilizará OpenMP para la ejecución paralela.

---

### Salidas

Los resultados del sistema se presentan en forma de archivos procesados y métricas.

* Archivos **BMP** resultantes del procesamiento paralelo, guardados en la carpeta de salida.
* **Tiempos de ejecución** obtenidos para la **Versión paralela**.

## Condiciones de Operación del Experimento

---

### Requisitos del Entorno

1.  Contar con un compilador que soporte la especificación OpenMP.
2.  Ejecutar el programa en un sistema operativo que soporte **multiprocesamiento**.
3.  El sistema debería disponer de **múltiples núcleos** (cores) para poder observar y medir mejoras significativas en el tiempo de ejecución gracias a la paralelización.
4.  Las imágenes de entrada deben estar estrictamente en formato **BMP descomprimido** (específicamente, de **24 bits** de profundidad de color).
5.  Se requiere acceso a la terminal para los siguientes pasos:

       * **Compilación del Proyecto con OpenMP:**
       ```bash
       gcc main.c funciones.c -o programa -fopenmp
       ```
       * **Ejecución del programa:**
       ```bash
       ./programa
       ```

### Especificaciones del Sistema
 
- **Lenguaje de programación:** C
- **Paralelización:** OpenMP
- **Sistema Operativo recomendado:** Linux (Ubuntu), macOS o Windows con MinGW
- **Arquitectura recomendada:** CPU multinúcleo
- **Formatos soportados:** BMP 24 bits
- **Compilador:** GCC con soporte para -fopenmp
- **Librerías utilizadas:**
   - OpenMP
   - Librerías estándar de C (stdio.h, stdlib.h, string.h)