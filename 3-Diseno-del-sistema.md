El funcionamiento del sistema inicia con un cliente que en envía un texto al servidor para que este lo lea, el servidor lo recibe y los divide en varias partes para que pueda ser analizado por segmentos por cada uno de los nodos del clúster; al finalizar el conteo de palabras se regresa al servidor los resultados y el servidor determina la palabra que más se repitió en todo el documento. 

Una vez definida la palabra se le envía al Arduino a través del driver generado en este proyecto haciendo uso de la biblioteca estática implementada como interfaz de esta comunicación. 
Por último, el Arduino recibe la palabra y la cantidad de veces que se repite y escribe ambos valores en un teclado externo. 

A continuación se muestra el diagrama de funcionamiento: 

![Diagrama de funcionamiento del sistema.](https://github.com/AlpizarGregory/RoboticTEC/blob/main/images/diagrama.jpg)