***
# Índice
***
* Introducción
    * Descripción del sistema y su finalidad
    * Conocimientos mínimos del usuario
* Funciones del sistema
* Funcionamiento
* Posibles errores o problemas que pueden surgir
* Preguntas frecuentes
* Datos de contacto
***
## Introducción

Los sensores eléctricos han sido por décadas el mecanismo estándar para medir fenómenos físicos y mecánicos. A pesar de su presencia, estos sensores tienen limitaciones como pérdidas de potencia y susceptibilidad a ser afectados por interferencia (ruido) electromagnética. La detección de fibra óptica es una excelente solución ante estos retos, usando luz en lugar de electricidad y fibra óptica estándar en lugar de cable de cobre. [ref](http://www.ni.com/white-paper/11821/es/)

![](https://s3.envato.com/files/223364540/Optic%20Fiber%20Background%2001_preview1%20.JPG)

La enorme cantidad de innovación en las últimas dos décadas en la optoelectrónica y las industrias de comunicación por fibra óptica ha reducido significativamente los precios en los componentes ópticos y han mejorado la calidad. Los sensores de fibra óptica e instrumentos se han movido de las aplicaciones de investigación experimental en el laboratorio a un amplio uso y aplicabilidad en aplicaciones en campo como monitoreo de condición estructural.

## Descripción del sistema y su finalidad

Este proyecto consta de una recámara donde es posible depositar un sensor FBG de Fibra Óptica para caracterizar su Responsividad (Potencia vs Temperatura).
Usando comunicación wifi el usuario obtiene el comportamiento de la potencia óptica con el cambio en temperatura y tiempo. Los sensores FBG (Rejilla de fibra de Bragg) están diseñados para su uso en aplicaciones de medición e instrumentación. Basan su principio de funcionamiento en la variación de la longitud de onda que refleja dependiendo los cambios de temperatura o furza sobre el sensor. Estos sensores se encuentran dentro de tramos de Fibra Óptica.

## Conocimientos mínimos del usuario

El proyecto hace uso de sensores de Fibra Óptica por lo que en primer lugar es necesario tener las nociones básicas acerca de esta tecnología usada ampliamente en comunicaciones.

[ABC de la Fibra Óptica](http://www.mintic.gov.co/portal/vivedigital/612/w3-article-5342.html)

![](http://www.eluniversal.com.co/sites/default/files/201409/optical-fiber-ethernet-cable.jpg)

### ¿Qué es Fibra Óptica?

La fibra óptica se compone de filamentos de vidrio, aunque algunas veces se pueden encontrar de plástico. La forma de enviar información a través de la fibra óptica es a través de haces de luz, los cuales viajan dentro de ella. En telecomunicaciones, es el medio de transmisión más utilizado gracias a la gran capacidad que tiene de enviar información, ya que a través de un hilo de fibra óptica se pueden enviar millones de bits por segundo (bps) y acceder a servicios de manera simultánea con gran velocidad y calidad.

### ¿Por qué se usa?
Gracias a su composición, la fibra óptica permite adaptarse a diferentes tipos de condiciones geográficas, ya que el cable de fibra óptica es más liviano, lo cual permite una fácil instalación sobre redes de energía, viales y de gasoductos, entre otras, con importantes características técnicas para su funcionamiento, además, como es la inmunidad al ruido y a las interferencias electromagnéticas.

![](https://www.adslzone.net/app/uploads/2017/02/fibra-optica.jpg)

## Funciones del sistema

Se pretende desarrollar un sistema económico de caracterización para sensores de temperatura ópticos, de funcionamiento remoto que reporte el estado en tiempo real.
Este proyecto consta de una recámara controlada que permite observar la información de un un FBG y de un sensor externo que permite caracterizar la Responsividad (Potencia vs Temperatura) de sensores de Fibra Óptica.
Usando comunicación vía wifi el usuario obtiene el comportamiento de la potencia óptica con el cambio en temperatura y tiempo.
El dispositivo permite caracterizar la responsividad (Curva Potencia vs Temperatura) de cualquier sensor FBG. Para esto la Cámara de Caracterización de Temperatura está diseñada de forma que es fácil colocar el sensor en la posición para realizar las mediciones. 

## Funcionamiento

Desde el computador:
+ Abra la Interfaz Gráfica. En esta se podrá visualizar tres gráficas. En las dos primeras se podrar ver la potencia del fotodetector y la Temperatura en la Recámara de Caracterización. La tercera gráfica corresponde a la Responsibidad del sensor (Potencia vs Temperatura). Adicionalmente se observa un icono azul que debe encender y apagar en el momento en que se realice la conexión.

![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24251768_2000064036687484_1113047782_n.png?oh=599c32aa05ab17a1d6efa1262435f65b&oe=5A205530)

+ Ejecutar el archivo queejecuta el servidor en el computador. Para esto abra una terminal de Linux en donde tenga el archivo "server.py" y escriba:

```txt
./program.sh
```

Desde La Recámara de caracterización:
+ Es necesario ubicar la fibra ótica en posición antes de energizar la Recámara de Caracterización.
+ Abra la tapa superior de la Recámara.
![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24172503_1763730096973499_367330226_n.jpg?oh=4eb38f2efc37b1ed8ce9354b8de81d86&oe=5A1FFC4E)
+ A continuación se abre el tubo negro de material PVC, por la parte donde se encuentra un pequeño ventilador.
![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24171594_1763730110306831_1517305011_n.jpg?oh=0585d788591d7f1212ea1cdefb886f91&oe=5A207545)
+ Ubique la fibra óptica de modo que el sensor FBG quede ubicado en el centro del dispositivo, entre las resistencias (Prismas Blancos) cerca al sensor (Rectángulo pequeño negro).
![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24204942_1763730070306835_480104833_n.jpg?oh=00eeb1d95b9eade7ad7fdf7687464d12&oe=5A2078DF)
+ Los extremos de la fibra óptica deben salir por las ranuras ubicadas en los costados laterales.
![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24204988_1763730066973502_263289379_n.jpg?oh=fdb9a2e806d15d521a87956e10314deb&oe=5A204E79)
+ Cierre la tapa del tuvo negro verificando que los extremos de la fibra encaje en las cunetas metaĺicas.
+ Cierre la tapa superior de la Recámara de Caraterización.
+ A continuación se debe conectar el cable de alimentación a la red de energía eléctrica.
![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24203561_1763730153640160_465683394_n.jpg?oh=9d151b767cc51e17d1573b2b001fe56d&oe=5A201B2D) 
+ Conectese a la red Wifi del dispositivo. Estaa se llama "Omega-37AD" y la contraseña es "12345678"
![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24252269_2000064050020816_2009219269_n.png?oh=b6651933da071f76e18cfba47bac6703&oe=5A21417D)
+ Espere tres minutos a que la Recámara de Caracterización reconozca la red Wifi.
+ El dispositivo que realiza las mediciones y envío de datos al computador funciona de manera automática en el momento que se conecta a wifi.
+ Observe la información medida en las gráficas vistas desde el computador.
+ Para apagar el sistema desenergice el dispositivo y espere a que la recámara de Caracterización se nfrie ya que en el proceso de medición puede haber altas temperaturas que pueden provocar quemaduras.
+ Retire la fibra óptica.

## Preguntas frecuentes

* ¿No me aparece la red Wifi "Omega-37AD" en mi computador?
Espere unos minutos y verifique de nuevo. Si aún no aparece, desconecte la alimentación y vuelva a conectar. Si despues de esto no se conecta, desactive la red wifi de su computador y vuelva a conectar.
* ¿No me puedo conectar a internet mientras está funcionando el dispositivo?
Debido a que la Recámara de Caracterización genera su propia red Wifi para conectarse inalámbricamente con el computador del usuario, no se puede hacer conexióń a otra red Wifi mientras el dispositivo está en funcionamiento.
* ¿Puedo quitar el icopor?
Depende. El Icopor de la Recámara de Caracterización permite mantener la temperatura en el interior de maner a uniforme, por lo que suuso es obligatorio mientras el dispositivo esté en funcionamiento. Otra solución en caso de que el material esté desgastado por el uso, es posible cambiarlo por otro material termoaislante como por ejemplo lámina de corcho.
* ¿Cómo se en que parte de la fibra óptica está el sensor?
La Fibra óptica con el sensor de temperatura tiene dos márcas de color diferente al resto. En la mitad de estas dos másrcas se encuentra el sensor FBG por lo que deber colocar esta sección lo más cerca posible al sensor de temperatura (Pequeño rectángulo negro)
* ¿Qué pasa si quiero cambiar la tarjeta?
Si desea cambiar la tarjeta para cambiarla por otra de mejores prestaciones o para hacer mantenimiento es posible retirar la parte interna de la cámara. Antes de realizar cualquier operación verifique que el dispositivo está desenergizado de la red de alimentación eléctrica. A continuación retire las paredes termoaislantes y luego el bloque con el tubo negro donde se deposita la fibra óptica, en dónde se encuentra el sensor. El sensor y otras conexiones van hacia la tarjeta por lo que es necesario retirar esta sección con cuidado.

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24171798_10208680639808470_75362684_n.jpg?oh=38ae809796b7b834e2185552065efe5b&oe=5A206B3E)

* ¿Cómo activo el proceso de medición?
El proceso de medición se activa de manera automática cuando se conecta el computador a la red Wifi del dispositivo. Usted debería poder visualizar los datos en la interfaz gráfica.

* ¿Me conecto a la red wifi pero no hay mediciones en la pantalla?
En primer lugar verifique que el sistema se encuentra conectado a la red de alimentación eléctrica. Verifique que no se ha desconectado la red Wifi de la Recámara de Caracterización o reinicie el dispositivo. En caso de no presentarse solución, contacte a los desarrolladores para recibir soporte.

## Datos de contacto

En caso de requerirse mantenimiento del dispositivo, puede contactarse directamente con los desarrolladores del proyecto. Los correos de contacto son:

* Juan Pablo Cañón Robayo (jpcanonr@unal.edu.co)
* Jeison Julián Vargas Rojas (jejvargasro@unal.edu.co)
* Oscar Alberto Martinez Rodriguez (osamartinezro@unal.edu.co)
