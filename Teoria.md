# Teoría

## Device Drivers

Un *device driver* es un componente fundamental en los sistemas operativos que permite la comunicación entre el hardware y el software. En RoboticTEC, desarrollamos un driver como módulo del kernel de Linux para controlar la mano robótica, facilitando que el sistema operativo gestione el dispositivo y traduzca las instrucciones a acciones físicas. Este enfoque modular permite una integración eficiente y segura del hardware con el sistema operativo, tal como lo describe Tanenbaum y Bos en su libro sobre sistemas operativos [1].

## Procesamiento Distribuido y OpenMPI

El procesamiento distribuido permite dividir una tarea compleja en varias partes que se ejecutan simultáneamente en diferentes nodos o computadoras, mejorando el rendimiento y la escalabilidad. En nuestro proyecto, OpenMPI se utiliza para distribuir la carga de trabajo entre varios nodos que colaboran en el descifrado de un texto cifrado. Esta técnica es un ejemplo práctico de cómo se puede aplicar el paralelismo para optimizar el uso de recursos, una estrategia ampliamente recomendada en sistemas modernos [1].

## Algoritmos de Cifrado

El cifrado protege la confidencialidad de la información mediante la transformación de datos legibles en formatos codificados. En RoboticTEC, se implementa un cifrado carácter por carácter para garantizar la seguridad durante la transmisión del archivo entre el cliente y el servidor. La capacidad de manejar datos cifrados de manera eficiente es vital para mantener la integridad y privacidad en sistemas distribuidos, un aspecto que Tanenbaum y Bos destacan como esencial en la seguridad de los sistemas operativos [1].

## Integración Hardware-Software

La interacción efectiva entre hardware y software es clave para el funcionamiento de sistemas complejos. En nuestro proyecto, una biblioteca específica se encarga de comunicar la aplicación con el driver, permitiendo que la mano robótica realice movimientos precisos basados en comandos de software. Esta separación en capas y la clara definición de interfaces facilitan el desarrollo y mantenimiento del sistema, siguiendo principios descritos en la literatura académica sobre sistemas operativos [1].

## Referencias

[1] Tanenbaum, A. S., & Bos, H. (2022). *Modern Operating Systems* (4th Edition). Pearson.
