![header](https://user-images.githubusercontent.com/18532071/33242515-3861b1ae-d2a4-11e7-8edb-1747362d0f8b.jpg)
# **Validación de sensores de temperatura por FBG**

Se pretende desarrollar un sistema  económico de  caracterización para sensores de temperatura ópticos, de funcionamiento remoto que reporte el estado en tiempo real.

### Aplicación

Los sensores FBG (Rejilla de fibra de Bragg) están diseñados para su uso en aplicaciones de medición e instrumentación.
Estos son los elementos fundamentales sobre los que se basan la mayoría de los sensores de fibra óptica.
Cuando la fibra donde se encuentra el FBG está expuesta a la tensión o la temperatura, la frecuencia de la luz a la que funciona cambia y es por esto que es importante caracterizarlos en estas dos variables para observar que tanto cambia su comportamiento.
Los FBG se usan en aplicaciones que van desde experimentos básicos hasta la construcción de transductores complejos que contienen uno o más FBG. [1]

### Ventajas de los sensores FBG [1]

* Longevidad: Resistente a los rayos, la corrosión, EMI (Interferencia electromagnética).
* Pasivo: Sin peligro de chispas.
* Multiplexación: Muchos sensores y pocos cables.
* Versatilidad: Tamaño pequeño, largas distancias y detectar muchas propiedades de un sistema.

## ¿De qué trata el proyecto?

Debido a que los sensores FBG son sensibles a cambios de temperatura y tensión, se pretende crear una cámara que permita caracterizar el sensor ante cambios de temperatura. La principal motivación es desarrollar un dispositivo económico, ya que un sistema comercial de este tipo puede tener un precio de $4000 dolares.

![red](https://user-images.githubusercontent.com/22533525/33242509-2a0dba26-d2a4-11e7-9fdf-034a88bf3038.png)

Usando comunicación vía wifi el usuario puede ver en tiempo real la característica potencia óptica vs el cambio en temperatura y su cambio en el tiempo, lo que hace posible determinar su responsividad.

***
## ¿Cómo funciona nuestro proyecto?

Se realiza un barrido controlado de la temperatura de la "Cámara de Caracterización" y se registra el comportamiento del sensor. Adicionalmente se registra la potencia de un detector de luz conectado a la fibra óptica. La idea es obtener una gráfica de Potencia contra Temperatura. Esta gráfica permite ver el comportamiento de la fibra al aumentar la temperatura y como se desplaza la frecuencia de funcionamiento. La potencia en el Detector de luz (Fotodetector) aumenta a medida que aumenta la frecuencia de funcionamiento de la fibra óptica, debido a los cambios de temperatura.

![red](https://user-images.githubusercontent.com/22533525/33242506-24d9e2fa-d2a4-11e7-999b-fa7f6b859a09.png)


## Especificaciones del sistema
### Elementos del sistema

El sistema se compone básicamente de 3 etapas. En la primera un LASER envía una señal (Luz) a través de un cable de Fibra Óptica hacia la Cámara de Caracterización de Temperatura donde se reflejará una parte. Esta parte de luz reflejada llega al Circulador que permite desviar la luz hacia un detector (Fotodetector) para medir la potencia y posteriormente obtener la gráfica de interés, Potencia vs. Temperatura.

![red](https://user-images.githubusercontent.com/22533525/33242500-1e960f18-d2a4-11e7-8250-b4a9aa32e0fc.png)

* Cámara de Caracterización:

Dentro de la cámara de Caracterización se procederá a controlar la temperatura del ambiente haciendo uso de resistencias de potencia (Para aumentar la temperatura) y un ventilador (Para disminuir la temperatura). La cámara se aisla termicamente usando un recubrimiento de poliestireno expandido (Más conocido en Colombia como ICOPOR), para evitar que factores externos modifiquen la medición..

![red](https://user-images.githubusercontent.com/22533525/33242510-2c0b4af0-d2a4-11e7-8f74-8dff54bb18ec.png)

   + Sensor:
Se utiliza el sensor de temperatura LM35 que tiene una precisión calibrada de 1 °C. Su rango de medición abarca desde -55 °C hasta 150 °C. La salida es lineal y cada grado Celcius equivale a 10 mV. Para mayor información, consultar la Hoja de Datos (Datasheet): [LM35](http://www.ti.com/lit/ds/symlink/lm35.pdf)

   + Actuadores:
       - Resistencias de Potencias: Son elementos con la forma de tizas blancas duras, que se oponen al paso de corriente. Cuando la corriente es alta, disipan energía en forma de calor. Debido a esta característica, se utilizan para aumentar la temperatura en la Cáma de Caracterización.

       - Ventilador: Se utiliza un ventilador alimentado por 12 voltios de 18 vatios de potencias, para disminuir la temperatura de la Cámara de Caracterización. El ventilador es similar al de la siguiente imagen:

![red](http://www.conectrolinformatica.com/2160-1914-thickbox/ventilador-de-caja-12v-dc-014a-konig-120x120x25-mm-3-pines-.jpg)

* Placa de desarrollo: Se utiliza una placa que integra un microcontrolador STM32F100 y una Onion Omega 2+. La Onion Omega 2+ es un computador Linux diseñado especificamente para contruir aplicaciones cenectadas por Hardware. Para utilizar esta placa se utiliza el entorno de desarrollo ChibiOs.

* Alimentación: Para alimentar el sistema se utiliza el cargador de un computador que proporciona un voltaje de 19 voltios y una corriente máxima de 4 amperios.

### Funciones

El dispositivo permite caracterizar la responsividad (Curva Potencia vs Temperatura) de cualquier sensor FBG. Para esto la Cámara de Caracterización de Temperatura está diseñada de forma que es fácil colocar el sensor en la posición para realizar las mediciones.
#### Procedimiento
+ Es necesario que se abra la tapa superior del dispositivo.
+ A continuación se abre el tubo de material PVC, por la parte donde se encuentra el ventilador.
+ Se coloca el sensor FBG, entre las resistencias cerca al sensor.
+ Se cierra el tubo.
+ Se cierra la caja de caracterización. 

### Restricciones
+ Debido a que la Cámara de caracterización usa resistencias de potencia, las mediciones se realizan a intervalos relativamente largos de tiempo, pudiendose demorar unos cuantos minutos. Además el calentamiento de las resistencias no es uniforme, lo que hace que se pueda gastar más tiempo en llegar a determinada temperatura.
+ 
+

*** 
## Modelo del sitema
### Bloques básicos

![basico](https://user-images.githubusercontent.com/22533525/33243928-89ffbe26-d2bc-11e7-9e9d-9b933a44361a.png)

### Diseños previos
*** 
## Arquitectura del sistema
### Funcionalidad de los periféricos

+ ADC: Un convertidor análogo a digital (ADC) es un dispositivo que convierte una cantidad física continua (usualmente voltaje) a un número digital que representa la amplitud de dicha cantidad.
En el caso de este proyecto es necesario usar dos ADC. El primero se encarga de leer la información (Temperatura) que está proporcionando el sensor. El otro lee la información del detector de lus (Foto detector) para ver la potencia que se está recibiendo del sensor FBG.

+ PWM: La Modulación con Pulsos (PWM) es una técnica usada para transformar un mensaje en ciclo útil de una señal cuadrada. Aunque esta técnica de modulación se puede utilizar para codificar información para transmistirla, su uso principal es controlar las fuentes de alimentación y los dispositivos eléctricos, como motores.
En el caso de este proyecto de utiliza un PWM para variar la potencia del ventilador; de modo que 0% de PWM es mínima potencia en el ventilador y 100% de PWM es máxima potencia.

+ SPI: (Serial Peripheral Interface) es un protocolo de comunicación. Se conforma de una línea de reloj, dato entrante, dato saliente y un pin de chip select, que conecta o desconecta la operación del dispositivo con el que uno desea comunicarse. Este periférico es utilizado para operar la fuente del LASER conectado a la Fibra Óptica.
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
