# **Validación de sensores de temperatura por FBG**

Se pretende desarrollar un sistema  económico de  caracterización para sensores de temperatura ópticos, de funcionamiento remoto que reporte el estado en tiempo real.


![Esquema General](/home/jp/Documentos/proyecto.png)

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

![red](https://user-images.githubusercontent.com/22533525/29154070-33a205a8-7d57-11e7-8939-33fca7585b63.jpg)

Usando comunicación vía wifi el usuario puede ver en tiempo real la característica potencia óptica vs el cambio en temperatura de forma controlada o por barrido. Lo anterior se lleva a cabo usando la propiedad de los sensores FBG (Fiber Bragg Grating) de cambiar la longitud de onda reflejada en concordancia con la variación de temperatura en el ambiente, al tener control de la temperatura a la que se somete el sensor es posible determinar su responsividad.

***
## ¿Cómo funciona nuestro proyecto?

Lo anterior se realizará por medio de un barrido en temperatura sobre el sensor, obteniendo así en cada una la potencia de la señal óptica reflejada por el sensor.


## Especificaciones del sistema
### Elementos del sistema
* Cámara de Caracterización
*
### Restricciones
### Funciones encontradas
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
