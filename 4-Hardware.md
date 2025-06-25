## Kit utilizado y adaptación del brazo robótico

El prototipo físico de la mano robótica se construyó utilizando como base el **Kit de brazo robótico de Arduino de Electro CR** [(link al producto)](https://electrocr.tech/tienda/brazo-robotico-de-arduino/). Este kit es un conjunto completo diseñado para proyectos de robótica con Arduino, que incluye servomotores, estructuras y componentes mecánicos.

### Adaptaciones realizadas

Para ajustarse a los requerimientos específicos del proyecto **RoboticTEC**, se realizaron modificaciones en el kit original:

- Se retiraron algunas piezas mecánicas innecesarias para simplificar el diseño y adaptarlo a la función principal de digitar en teclado.
- Se ajustaron las posiciones y montajes de los servomotores para optimizar el rango de movimiento necesario, especialmente en la base, extensión y flexión del brazo.
- Se incorporaron elementos personalizados para señalizar la finalización de la escritura, como encendido de LED o movimientos específicos al terminar.

## Hardware utilizado

El prototipo físico del brazo robótico se construyó utilizando los siguientes componentes principales:

- **3 servomotores SG90 de 180 grados:**  
  Estos servos de tipo micro ofrecen un rango de movimiento de 180 grados y son ideales para aplicaciones de precisión en proyectos pequeños como este.  
  - Servo en pin 7 para la rotación de la base.  
  - Servo en pin 9 para la extensión (estirar) del brazo.  
  - Servo en pin 8 para la flexión (doblar) del brazo.

- **Placa Arduino Uno R3:**  
  Utilizada como controlador principal del sistema, la placa Arduino Uno R3 proporciona los pines PWM necesarios para controlar los servomotores y gestionar la lógica de movimiento del brazo robótico.

- **Placa protoboard pequeña (proto):**  
  Para realizar las conexiones eléctricas entre servos y Arduino.

- **Piezas del kit de brazo robótico de Electro CR:**  
  Estructuras y componentes mecánicos adaptados para el montaje y funcionamiento del brazo, ajustados según los requerimientos del proyecto.

