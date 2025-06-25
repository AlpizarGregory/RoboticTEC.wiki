El funcionamiento del sistema inicia con un cliente que en envía un texto al servidor para que este lo lea, el servidor lo recibe y los divide en varias partes para que pueda ser analizado por segmentos por cada uno de los nodos del clúster; al finalizar el conteo de palabras se regresa al servidor los resultados y el servidor determina la palabra que más se repitió en todo el documento. 

Una vez definida la palabra se le envía al Arduino a través del driver generado en este proyecto haciendo uso de la biblioteca estática implementada como interfaz de esta comunicación. 
Por último, el Arduino recibe la palabra y la cantidad de veces que se repite y escribe ambos valores en un teclado externo. 

A continuación se muestra el diagrama de funcionamiento: 

![Diagrama de funcionamiento del sistema.](https://github.com/AlpizarGregory/RoboticTEC/blob/main/images/diagrama.jpg)

EL siguiente esquema muestra cómo las diferentes capas del sistema interactúan para lograr la comunicación y control de la mano robótica, desde la aplicación cliente hasta el hardware físico a través del driver y la biblioteca estática.

![Diagrama de capas del proyecto RoboticTEC](https://github.com/AlpizarGregory/RoboticTEC/blob/main/images/Diagrama%20de%20capas.png)

*El diagrama muestra la arquitectura en capas del proyecto RoboticTEC, desde la aplicación cliente que envía datos cifrados, pasando por el servidor distribuido que procesa la información, la biblioteca que controla el hardware, el driver del sistema operativo, hasta el brazo robótico físico que ejecuta los movimientos.*
