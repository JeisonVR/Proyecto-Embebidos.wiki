![header](https://user-images.githubusercontent.com/18532071/33242515-3861b1ae-d2a4-11e7-8edb-1747362d0f8b.jpg)
# **Validación de sensores de temperatura FBG**
***
Juan Pablo Cañón Robayo
Jeison Julian Vargas Rojas
Oscar Alberto MartinezRodriguez
***
Se pretende desarrollar un sistema  económico de  caracterización para sensores de temperatura ópticos, de funcionamiento remoto que reporte el estado en tiempo real.

Este proyecto consta de una recámara controlada que permite observar la información de un un FBG y de un sensor externo que permite caracterizar la Responsividad (Potencia vs Temperatura) de sensores de Fibra Óptica. 

![esquema](https://user-images.githubusercontent.com/18532071/33245426-b06aeaa4-d2d5-11e7-8389-4e6e56d71af3.png)

Usando comunicación vía wifi el usuario obtiene el comportamiento de la potencia óptica con el cambio en temperatura y  tiempo.

### Aplicación

Los sensores FBG (Rejilla de fibra de Bragg) están diseñados para su uso en aplicaciones de medición e instrumentación.
Basan su principio de funcionamiento en la variación de la longitud de onda que refleja dependiendo los cambios de temperatura o tensión sobre el sensor. Estos sensores se encuentran dentro de tramos de Fibra Óptica:

![fbg](https://user-images.githubusercontent.com/18532071/33245290-bb52a99a-d2d3-11e7-9b8f-38bd848d21cb.png) 

### [Ventajas de los sensores FBG](http://www.micronoptics.com/wp-content/uploads/2017/07/os1100-1.pdf)

* Longevidad: Resistente a los rayos, la corrosión, EMI (Interferencia electromagnética).
* Pasivo: Sin peligro de chispas.
* Multiplexación: Muchos sensores y pocos cables.
* Versatilidad: Tamaño pequeño, largas distancias y detectar muchas propiedades de un sistema.

***
## Modelo del sistema
### Bloques básicos

![basico](https://user-images.githubusercontent.com/22533525/33243928-89ffbe26-d2bc-11e7-9e9d-9b933a44361a.png)
Esquema básico de conexión del proyecto incluyendo los dispositivos usados y sus conexiones.

### Flujo de información

A continuación se muestra el flujo de información en el proyecto. En primer lugar se conecta la fibra óptica al LASER con el [circulador](http://nemesis.tel.uva.es/images/tCO/contenidos/tema2/imagenes_tema2_3/image031.bmp) y se deposita en la Recámara de Caracterización. Luego la placa de desarrollo (STM+Onion) toma la información de el sensor de temperatura dentro de la Recamara (Variable temperatura) y del Detector de Luz (Variable Potencia). A continuación la placa de desarrollo envía esta información hacia el computador. Todo esto se realiza al mismo tiempo que la placa controla los actuadores (Resistencias de potencia y ventilador) usando la información que toma del sensor de temperatura.

![bloques](https://user-images.githubusercontent.com/18532071/29152270-2c6d4ca8-7d4c-11e7-94e7-da6358f1608d.png)
El usuario interactúa desde su computador por medio de wifi.

***
## REFERENCIAS
1. Fiber Bragg Grating, OS1100. Disponible en: [http://www.micronoptics.com/](http://www.micronoptics.com/wp-content/uploads/2017/07/os1100-1.pdf)
2. National Instruments, Fundamentos de la Detección Óptica FBG. Disponible en: [http://www.ni.com](http://www.ni.com/white-paper/11821/es/)
3. Circulador Óptico. Disponible en: [http://nemesis.tel.uva.es/](http://nemesis.tel.uva.es/images/tCO/contenidos/tema2/imagenes_tema2_3/image031.bmp)
