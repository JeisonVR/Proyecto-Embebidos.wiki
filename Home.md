![](https://www.teledynedalsa.com/images/imaging/fiberopticheader.jpg)
# **Validación de sensores de temperatura FBG**

Se pretende desarrollar un sistema  económico de  caracterización para sensores de temperatura ópticos, de funcionamiento remoto que reporte el estado en tiempo real.


### Aplicación

Los sensores FBG (Rejilla de fibra de Bragg) están diseñados para su uso en aplicaciones de medición e instrumentación, su principio de funcionamiento consiste en la variación en longitud de onda que las rejillas reflejan cuando son expuestas a cambios en tensión o temperatura.
![fbg](https://user-images.githubusercontent.com/18532071/33242298-8b75f188-d2a0-11e7-86e6-ec1c6721b19a.png)
### Ventajas de los sensores FBG [1]

* Longevidad: Resistente a los rayos, la corrosión, EMI (Interferencia electromagnética).
* Pasivo: Sin peligro de chispas.
* Multiplexación: Muchos sensores y pocos cables.
* Versatilidad: Tamaño pequeño, largas distancias y detectar muchas propiedades de un sistema.

## ¿De qué trata el proyecto?

Debido a que los sensores FBG son sensibles a cambios de temperatura y tensión, se pretende crear una cámara que permita caracterizar el sensor ante cambios de temperatura. La principal motivación es desarrollar un dispositivo económico, ya que un sistema comercial de este tipo puede tener un precio de $4000 dolares.

![red](https://user-images.githubusercontent.com/22533525/29154070-33a205a8-7d57-11e7-8939-33fca7585b63.jpg)

Usando comunicación vía wifi el usuario puede ver en tiempo real la característica potencia óptica vs el cambio en temperatura de forma controlada o por barrido. Lo anterior se lleva a cabo usando la propiedad de los sensores FBG (Fiber Bragg Grating) de cambiar la longitud de onda reflejada en concordancia con la variación de temperatura en el ambiente, al tener control de la temperatura a la que se somete el sensor es posible determinar su responsividad.

***
## ¿Cómo funciona nuestro proyecto?

Se realiza un barrido controlado de la temperatura de la "Cámara de Caracterización" y se registra el comportamiento del sensor. Adicionalmente se registra la potencia de un detector de luz conectado a la fibra óptica. La idea es obtener una gráfica de Potencia contra Temperatura. Esta gráfica permite ver el comportamiento de la fibra al aumentar la temperatura y como se desplaza la frecuencia de funcionamiento. La potencia en el Detector de luz (Fotodetector) aumenta a medida que aumenta la frecuencia de funcionamiento de la fibra óptica, debido a los cambios de temperatura.



## Especificaciones del sistema
### Elementos del sistema
* Cámara de Caracterización: 
   + Sensor:
Se utiliza el sensor de temperatura LM35 que es un sensor de temperatura con una precisión calibrada de 1 °C. Su rango de medición abarca desde -55 °C hasta 150 °C. La salida es lineal y cada grado Celcius equivale a 10 mV. La conexión se realiza de la siguiente forma:


Para mayor información, consultar la Hoja de Datos (Datasheet): [LM35](http://www.ti.com/lit/ds/symlink/lm35.pdf)

   + Actuadores:
   + 
* Placa de desarrollo
* Alimentación

### Funciones
### Restricciones

*** 
## Modelo del sitema
### Bloques básicos
### Diseños previos
*** 
## Arquitectura del sistema
### Funcionalidad de los periféricos
*** 
## Prototipado y pruebas
### Diseño de la planta
### Consideraciones
### Trabajos previos (Otras plantas)
*** 
## Documentación
*** 


### Diagrama de bloques
![bloques](https://user-images.githubusercontent.com/18532071/29152270-2c6d4ca8-7d4c-11e7-94e7-da6358f1608d.png)

### Prototipo

![embebidos](https://user-images.githubusercontent.com/22533525/29154069-31578d9a-7d57-11e7-969d-a581dcdf8c69.jpg)


***
## REFERENCIAS
1. Fiber Bragg Grating, OS1100. Disponible en: [http://www.micronoptics.com/](http://www.micronoptics.com/wp-content/uploads/2017/07/os1100-1.pdf)
2. National Instruments, Fundamentos de la Detección Óptica FBG. Disponible en: [http://www.ni.com](http://www.ni.com/white-paper/11821/es/)
