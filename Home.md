![header](https://user-images.githubusercontent.com/18532071/33242515-3861b1ae-d2a4-11e7-8edb-1747362d0f8b.jpg)
# **Validación de sensores de temperatura por FBG**

Se pretende desarrollar un sistema  económico de  caracterización para sensores de temperatura ópticos, de funcionamiento remoto que reporte el estado en tiempo real.

### Aplicación

Los sensores FBG (Rejilla de fibra de Bragg) están diseñados para su uso en aplicaciones de medición e instrumentación.
Basan su principio de funcionamiento en la variación de la longitud de onda que refleja dependiendo los cambios de temperatura o tensión sobre el sensor.

![fbg](https://user-images.githubusercontent.com/18532071/33245290-bb52a99a-d2d3-11e7-9b8f-38bd848d21cb.png) 

### Ventajas de los sensores FBG [1]

* Longevidad: Resistente a los rayos, la corrosión, EMI (Interferencia electromagnética).
* Pasivo: Sin peligro de chispas.
* Multiplexación: Muchos sensores y pocos cables.
* Versatilidad: Tamaño pequeño, largas distancias y detectar muchas propiedades de un sistema.

## 
Este proyecto consta de una recámara controlada que permite observar la  nformación del FBG y de un sensor externo que permite caracterizar a responsividad del fbg ante cambios de temperatura. 

![esquema](https://user-images.githubusercontent.com/18532071/33245426-b06aeaa4-d2d5-11e7-8389-4e6e56d71af3.png)

Usando comunicación vía wifi el usuario tiene el comportamiento de la potencia óptica con el cambio en temperatura y su variación en el tiempo.

***
## Modelo del sitema
### Bloques básicos

![basico](https://user-images.githubusercontent.com/22533525/33243928-89ffbe26-d2bc-11e7-9e9d-9b933a44361a.png)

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
