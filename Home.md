# RoboticTEC - Proyecto 2

## Introducción
## Introducción

Este proyecto, llamado **RoboticTEC**, lo desarrollamos como parte del curso *Principios de Sistemas Operativos* en el Instituto Tecnológico de Costa Rica. El objetivo es aplicar varios temas vistos en clase de una forma práctica y real, como lo son el desarrollo de drivers, la interacción con hardware físico, la seguridad de la información y el procesamiento distribuido.

La idea principal es construir una “mano robótica” capaz de digitar una palabra automáticamente en un dispositivo con teclado. Esta mano estará conectada al sistema operativo mediante un *device driver* que nosotros mismos programamos en C. A través de una biblioteca personalizada, otras partes del sistema pueden enviarle comandos a la mano para indicarle que debe escribir.

Además de eso, implementamos un sistema cliente-servidor distribuido con OpenMPI. El cliente envía un archivo de texto cifrado, y el servidor lo reparte entre varios nodos para que lo procesen en paralelo y busquen cuál es la palabra que más se repite, en nuestro caso en la obra literaria del "Don Quijote de la Mancha" en inglés. Una vez encontrada, esa palabra es enviada a la "mano robótica" para que la digite.


## Contenido
- [Teoría](Teoria)
- [Ambiente de desarrollo](Ambiente-de-desarrollo)
- [Diseño del sistema](Diseno-del-sistema)
- [Hardware utilizado](Hardware)
- [Proceso de cifrado y descifrado](Cifrado-descifrado)