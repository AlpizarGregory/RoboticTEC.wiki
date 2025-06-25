# Ambiente de desarrollo

Durante el desarrollo del proyecto **RoboticTEC**, se utilizaron diversas herramientas de software que facilitaron la implementación del sistema distribuido, la integración con hardware embebido y la compilación de módulos. A continuación, se describen las herramientas y compiladores clave utilizados en el entorno de desarrollo.

## Herramientas de desarrollo

### Visual Studio Code

Utilizamos **Visual Studio Code (VSCode)** como editor de código fuente principal por su ligereza, amplia gama de extensiones y buena integración con Git. Su soporte para C/C++, resaltado de sintaxis, y funcionalidades como autocompletado y depuración, facilitaron el desarrollo ágil del proyecto.

### Arduino IDE y biblioteca `Servo.h`

Para la programación del prototipo de mano robótica basado en Arduino, se utilizó el **Arduino IDE**. Este entorno simplifica la carga de programas al microcontrolador. Se usó la biblioteca **`Servo.h`**, que permite controlar servomotores mediante comandos sencillos de posición angular, facilitando los movimientos simulados de ejes.

### Entorno Linux

Todo el desarrollo se realizó sobre el sistema operativo **Linux**, por su compatibilidad con herramientas de compilación avanzadas y la posibilidad de trabajar directamente con módulos del kernel. También se aprovecharon comandos de terminal para depuración, control de procesos y monitoreo de recursos.

### OpenMPI

**OpenMPI** es una biblioteca de paso de mensajes utilizada para programación distribuida. Fue clave para implementar el sistema clúster del servidor, permitiendo repartir la carga de descifrado del texto cifrado entre múltiples nodos de procesamiento de manera paralela. Su integración con `mpicc` facilitó la compilación de estos módulos.

### Sockets en C

La comunicación entre cliente y servidor se implementó mediante **sockets TCP en C**, permitiendo la transmisión confiable de archivos cifrados a través de red local. Esta técnica fue fundamental para la conexión entre procesos distribuidos.

### Git

**Git** fue el sistema de control de versiones utilizado a lo largo del desarrollo. Nos permitió trabajar de forma colaborativa, mantener un historial completo de cambios, revertir errores fácilmente y documentar el progreso del proyecto en un repositorio compartido en GitHub. Además, la documentación externa del proyecto se gestiona en la Wiki del mismo repositorio.

---

## Compiladores y herramientas de construcción

### GCC (GNU Compiler Collection)

**GCC** fue el compilador utilizado para compilar los módulos de bajo nivel del proyecto, como el driver del kernel y la biblioteca para el control de hardware. Permite una compilación eficiente en sistemas Linux, con control total sobre flags de advertencia, optimización y generación de binarios.

### MPICC
Mpicc es un wrapper de gcc que forma parte de OpenMPI. Se utilizó para compilar los programas que hacen uso de la API de MPI, como el servidor y los nodos de procesamiento distribuido. Simplifica el enlace con las bibliotecas MPI y asegura la portabilidad del código paralelo.

### ar (GNU Archiver)
ar es una herramienta utilizada para crear bibliotecas estáticas (.a) a partir de archivos objeto. En RoboticTEC, se usó para empaquetar funciones específicas de control del hardware en una biblioteca reutilizable, facilitando la modularidad y el mantenimiento del código.

### CMake
CMake se utilizó para automatizar la generación de archivos Makefile en proyectos con múltiples módulos. Esta herramienta permitió compilar la biblioteca, el cliente, el servidor y otros componentes de forma estructurada y con independencia del entorno específico.
